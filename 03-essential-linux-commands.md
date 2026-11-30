# Essential Linux Commands
> Master the core CLI commands to navigate, manage files, inspect logs, and search data on AWS EC2 instances.

---

## 1. Introduction
- Cloud servers run **headless Linux**—there is no mouse, desktop, or graphical file explorer.
- Essential commands let you move through directories, create/edit/delete files, read logs, and search configs over SSH.
- Every DevOps automation script (Bash, Ansible, CI/CD pipelines) is built on these foundational commands.
- **Analogy:** Think of the Linux CLI like driving a manual car—instead of clicking buttons on a screen, short commands give you direct, fast control over the engine.

---

## 2. Why Is It Needed?
- **No GUI on EC2:** Production servers omit graphical interfaces to save RAM, CPU, and reduce security risks.
- **Speed over SSH:** Checking a 50,000-line Nginx log with `tail` or `grep` over SSH takes milliseconds, whereas downloading it locally wastes time.
- **Automation & Scripting:** Tools like Jenkins, GitHub Actions, and Terraform provisioners rely on these exact commands to deploy apps.
- **Zero-dependency troubleshooting:** These utilities come pre-installed on nearly every Linux distribution, ready during outages.

---

## 3. How It Works
1. You type a command (e.g., `ls -la /var/log`) into your **Shell** (usually `bash`).
2. The shell splits the input into the **command** (`ls`), **flags/options** (`-la`), and **arguments** (`/var/log`).
3. The shell searches directories listed in `$PATH` (like `/usr/bin`) to find the matching executable binary (built-ins like `cd` and `pwd` run directly inside the shell).
4. The binary makes **system calls** to the Linux Kernel to read/modify the filesystem and prints results to Standard Output (`stdout`) or errors to Standard Error (`stderr`).

```text
[Your Terminal] --> [Shell (bash)] --> [Check built-in OR $PATH binary] --> [Linux Kernel] --> [Output on screen]
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `pwd` | Prints current working directory | No |
| `cd` | Changes current directory | No |
| `ls` | Lists files and directories | Only in restricted dirs (e.g., `/root`) |
| `mkdir` | Creates new directories | Only in system dirs (e.g., `/etc`, `/opt`) |
| `touch` | Creates an empty file or updates timestamp | Only in system dirs |
| `cp` | Copies files or directories | Only for system files |
| `mv` | Moves or renames files/directories | Only for system files |
| `rm` | Deletes files or directories permanently | Only for system files |
| `cat` | Prints entire file contents to terminal | Only for restricted files |
| `head` | Displays the first N lines of a file | Only for restricted files |
| `tail` | Displays the last N lines (or follows live logs) | Only for restricted files |
| `less` | Views large files one page at a time | Only for restricted files |
| `find` | Searches for files/folders by name, type, or size | Optional (avoids permission errors) |
| `grep` | Searches for text patterns inside files | Only for restricted files |
| `man` | Opens the built-in manual page for a command | No |

### Navigation: `pwd`, `cd`, `ls`
```bash
# Check where you are, list files with details and human-readable sizes
pwd
ls -lah
cd /var/log
```
Expected output:
```text
/home/ec2-user
total 16K
drwx------. 3 ec2-user ec2-user  95 Dec  1 01:10 .
drwxr-xr-x. 3 root     root      22 Dec  1 01:05 ..
-rw-------. 1 ec2-user ec2-user 124 Dec  1 01:10 .bash_history
```
- `ls -l`: Long format (permissions, owner, size, modified date).
- `ls -a`: Show hidden files starting with `.` (like `.ssh`, `.env`).
- `ls -h`: Human-readable file sizes (`K`, `M`, `G`).
- `cd ~` or `cd`: Return to your home directory; `cd ..` moves up one level; `cd -` switches to the previous directory.

### File & Directory Management: `mkdir`, `touch`, `cp`, `mv`, `rm`
```bash
# Create nested folders and an empty file, then copy and rename
mkdir -p app/config
touch app/config/settings.conf
cp app/config/settings.conf app/config/settings.conf.bak
mv app/config/settings.conf.bak app/config/backup.conf
```
Expected output:
```text
(No output on success; Linux follows "silence is golden" for file operations)
```
- `mkdir -p`: Creates parent directories automatically without errors if they already exist.
- `cp -r src/ dest/`: Copies directories recursively.
- `rm -i file`: Prompts for confirmation before deleting.
- `rm -rf dir/`: **Warning:** Permanently deletes a directory and everything inside without asking—double-check the path before running.

### Viewing Files & Logs: `cat`, `head`, `tail`, `less`
```bash
# Inspect top, bottom, and live updates of a log or config file
cat /etc/os-release
head -n 5 /etc/passwd
tail -n 20 -f /var/log/cloud-init.log
```
Expected output (`cat /etc/os-release` on Amazon Linux 2023):
```text
NAME="Amazon Linux"
VERSION="2023"
ID="amzn"
PRETTY_NAME="Amazon Linux 2023.x"
```
- `head -n 10` / `tail -n 10`: Show first or last 10 lines (default is 10).
- `tail -f`: Follows a file in real time as new log lines are written (`Ctrl+C` to exit).
- `less file`: Scroll with `Up`/`Down` or `Space`, search with `/keyword`, press `q` to quit. Best for huge files.

### Searching & Help: `find`, `grep`, `man`
```bash
# Find all .conf files in /etc and search for "Port" inside sshd_config
sudo find /etc -type f -name "*.conf"
grep -in "port" /etc/ssh/sshd_config
man grep
```
Expected output (`grep -in "port" /etc/ssh/sshd_config`):
```text
13:#Port 22
95:#GatewayPorts no
```
- `find <path> -type f -name "*.log"`: `-type f` matches files (`d` for directories); `-iname` ignores case.
- `grep -i`: Case-insensitive search; `-r`: recursive across directories; `-n`: show line numbers.
- `man <cmd>`: Opens official documentation (press `q` to exit).

> **Amazon Linux 2023 vs Ubuntu differences:**
> - **Default user:** `ec2-user` on Amazon Linux 2023; `ubuntu` on Ubuntu.
> - **Minimal images:** Minimal AMIs may omit `man` pages or `less` by default (install with `sudo dnf install man-db less -y` on AL2023 or `sudo apt install man-db less -y` on Ubuntu).
> - **System logs:** Ubuntu stores general system logs in `/var/log/syslog`; AL2023 uses `systemd-journald` (`journalctl`) and `/var/log/cloud-init.log` for boot logs.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Build a Project Directory Structure
1. Confirm your starting location and create a nested workspace:
```bash
pwd
mkdir -p ~/devops-lab/logs ~/devops-lab/configs
cd ~/devops-lab
ls -la
```
Expected output:
```text
/home/ec2-user
total 0
drwxr-xr-x. 4 ec2-user ec2-user 33 Dec  1 01:15 .
drwx------. 4 ec2-user ec2-user 95 Dec  1 01:10 ..
drwxr-xr-x. 2 ec2-user ec2-user  6 Dec  1 01:15 configs
drwxr-xr-x. 2 ec2-user ec2-user  6 Dec  1 01:15 logs
```
*Teaches:* Navigating with `pwd`/`cd` and creating multi-level folders safely with `mkdir -p`.

### Exercise 2: Create, Copy, and Rename Config Files
1. Create a sample config file, back it up, and rename the backup:
```bash
touch configs/app.conf
echo "PORT=8080" > configs/app.conf
echo "ENV=staging" >> configs/app.conf
cp configs/app.conf configs/app.conf.bak
mv configs/app.conf.bak configs/app.conf.old
ls -lh configs/
```
Expected output:
```text
total 8.0K
-rw-r--r--. 1 ec2-user ec2-user 22 Dec  1 01:18 app.conf
-rw-r--r--. 1 ec2-user ec2-user 22 Dec  1 01:18 app.conf.old
```
*Teaches:* Creating files (`touch`), preserving safe backups before edits (`cp`), and renaming (`mv`).

### Exercise 3: Inspect Real EC2 Boot Logs
1. View the start, end, and specific errors inside EC2's cloud-init log:
```bash
head -n 5 /var/log/cloud-init.log
tail -n 5 /var/log/cloud-init.log
grep -in "error\|warn" /var/log/cloud-init.log | head -n 5
```
Expected output:
```text
2026-12-01 01:05:11,102 - util.py[DEBUG]: Cloud-init v. 22.x running 'init-local'...
...
2026-12-01 01:05:24,410 - main.py[DEBUG]: Ran 14 modules with 0 failures
```
*Teaches:* Combining `head`, `tail`, and `grep` to triage real EC2 startup logs without opening the whole file.

### Exercise 4: Find Files and Read Documentation
1. Locate `.conf` files under `/etc` and check the flags for `tail`:
```bash
sudo find /etc -maxdepth 2 -type f -name "*.conf" | head -n 5
man tail
```
Expected output:
```text
/etc/resolv.conf
/etc/nsswitch.conf
/etc/sysctl.conf
/etc/chrony.conf
/etc/sudo.conf
```
*(Press `q` to exit `man tail`.)*
*Teaches:* Using `find` with depth/name filters and reading built-in manuals offline.

### Exercise 5: Cleanup Lab Files (and AWS Resources)
1. Remove only your practice folder safely:
```bash
cd ~
ls -ld ~/devops-lab
rm -ri ~/devops-lab
```
Expected output:
```text
drwxr-xr-x. 4 ec2-user ec2-user 33 Dec  1 01:15 /home/ec2-user/devops-lab
rm: descend into directory '/home/ec2-user/devops-lab'? y
...
```
2. Type `exit` to close SSH. If you launched a temporary EC2 instance just for this lab, **stop or terminate it** in the AWS Console to avoid ongoing EC2/EBS charges.

---

## 6. Real-World DevOps Usage
- **Live Incident Debugging (Nginx / App Servers):** Engineers run `tail -f /var/log/nginx/error.log` or `grep -rn "502" /var/log/nginx/` during outages to spot failing upstreams in seconds.
- **Config Backups Before Changes:** Before modifying `/etc/nginx/nginx.conf` or `/etc/ssh/sshd_config`, run `sudo cp file file.bak` so you can roll back immediately with `mv` if a reload fails.
- **CI/CD & Docker Troubleshooting:** Inside Jenkins build scripts or `docker exec -it <container> sh`, `ls`, `cat`, `env`, and `find` verify where artifacts and environment files were mounted.
- **Ansible & Configuration Audits:** Locating rogue configs across servers with `find /etc -name "*.conf"` and verifying settings via `grep`.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `Permission denied` | Reading/writing root-owned files (e.g., `/etc` or `/var/log/secure`) as `ec2-user`/`ubuntu` | Prefix the command with `sudo` (if authorized) or inspect permissions with `ls -l` |
| `rm: cannot remove 'dir': Is a directory` | Running `rm` without `-r` on a folder | Use `rmdir dir` (if empty) or `rm -r dir` (confirm path carefully first) |
| `No such file or directory` | Typo in path, wrong current directory, or relative vs absolute path confusion | Run `pwd` and `ls` to check your location and exact filename spelling (Linux is case-sensitive) |
| `bash: man: command not found` | Minimal cloud AMI lacks man-pages package | Install it: `sudo dnf install man-db man-pages -y` (AL2023) or `sudo apt update && sudo apt install man-db -y` (Ubuntu) |
| Terminal hangs after running `cat` on a huge file or `tail -f` | `tail -f` waits for new lines indefinitely; `cat` dumps megabytes of text | Press `Ctrl+C` to stop execution; use `less` instead of `cat` for large files |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `cat` and `less`?
   A: `cat` prints the entire file at once to stdout (good for small files), while `less` loads large files page by page without flooding the terminal.

2. Q: How do you view hidden files in a directory?
   A: Use `ls -a` (or `ls -la` for detailed listing). Hidden files in Linux start with a dot (`.`).

3. Q: What does `mkdir -p a/b/c` do compared to `mkdir a/b/c`?
   A: `mkdir -p` creates missing parent directories automatically and does not fail if the directory already exists; plain `mkdir` fails if `a` or `a/b` doesn't exist.

**Intermediate:**
4. Q: On an EC2 instance, users report HTTP 500 errors from an application logging to `/var/log/app/service.log`. How do you watch live errors and find when they started?
   A: Run `tail -f /var/log/app/service.log | grep -i "500\|error"` to monitor live failures, and `grep -n "500" /var/log/app/service.log | head -n 20` to find the earliest occurrences with line numbers.

5. Q: What is the difference between `find` and `grep`?
   A: `find` searches for **files and directories** based on metadata (name, size, type, age), whereas `grep` searches **inside file contents** for matching text or regex patterns.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| Navigation | `pwd` shows current path; `cd` changes it; `ls -lah` lists all files with sizes |
| File Operations | `mkdir -p` builds trees; `cp -r` copies dirs; `mv` moves/renames; `rm -rf` deletes permanently |
| Reading Files | `cat` for small files; `less` for large files; `head`/`tail -f` for log tops/live tails |
| Searching | `find` locates files by metadata; `grep -rn` searches text inside files |
| Help & Safety | `man <cmd>` opens docs; always verify `pwd` before `rm -rf` and back up configs with `cp` |

**Must-remember commands:**
```bash
pwd && ls -lah                  # Check current directory and inspect all files
mkdir -p dir/sub && touch file  # Create nested folders and an empty file
cp file file.bak                # Back up a config before editing
tail -n 50 -f /var/log/app.log  # Watch the last 50 lines of a log in real time
grep -rn "ERROR" /var/log/      # Recursively search for ERROR with line numbers
find /etc -type f -name "*.conf"# Find all .conf files under /etc
```

---
*Topic 03 of 20 | Linux Fundamentals for DevOps*
