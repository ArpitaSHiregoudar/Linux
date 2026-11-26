# Essential Linux Commands: Navigating and Managing the Server Without a Mouse

Master the core command-line tools to explore directories, inspect logs, manage files, locate binaries, and read documentation on any Linux server.

## What is it?

**Essential Linux commands** are the basic text instructions you type into a Linux terminal (shell) to move around the filesystem, create or edit files, search for data, and look up built-in help. Unlike Windows or macOS, where you double-click folders and drag files with a mouse, almost all production Linux servers have no graphical desktop at all.

**Real-World Analogy:**
Imagine working inside a massive, well-organized warehouse where all lights are controlled by voice commands instead of walking around manually:
- **Navigation (`pwd`, `cd`, `ls`)** is asking "Which aisle am I in?", walking to another aisle, and checking what boxes are on the shelf.
- **File operations (`mkdir`, `touch`, `cp`, `mv`, `rm`, `cat`, `head`, `tail`, `less`, `more`)** are building a new shelf, placing an empty folder, photocopying a document, moving a box, shredding paper, or reading pages from a thick manual.
- **Finding files (`find`, `locate`, `which`, `whereis`)** is calling warehouse security to track down a missing box or asking where a specific tool is stored.
- **Help (`man`, `--help`, `info`)** is opening the instruction booklet attached to every machine.

**Key Technical Terms:**
- **Shell (e.g., Bash):** The command-line interpreter that reads what you type and asks the Linux kernel to execute it.
- **Working Directory:** The specific folder your terminal session is currently sitting inside.
- **Path:** The address of a file or folder (e.g., `/var/log/nginx/error.log`).
- **Command Flags / Options:** Short switches like `-l` or `--help` that modify how a command behaves.
- **Arguments:** The target files or directories a command acts upon.

---

## Why is it needed?

When managing cloud servers (like AWS EC2 instances), Docker containers, or CI/CD runners, you connect remotely over SSH into a purely text-based terminal. There is no File Explorer, Recycle Bin, or graphical text editor.

Linux administrators and DevOps engineers rely on these essential commands every day to:
- **Inspect server health quickly:** Check configuration files and tail live application logs during an outage.
- **Automate repetitive tasks:** Combine commands cleanly inside Bash scripts and deployment pipelines.
- **Troubleshoot across distributions:** These core commands work consistently whether you log into Ubuntu, Debian, RHEL, Rocky Linux, or Alpine.
- **Operate safely with low overhead:** Text commands use tiny amounts of CPU, memory, and network bandwidth compared to graphical tools.

---

## How does it work?

When you type a command and press `Enter`, the shell does not magically guess where the program lives or what you mean. It follows a predictable sequence:

```mermaid
flowchart TD
    A["User types command in shell (e.g. ls -la /var/log)"] --> B["Shell splits command name, options, and arguments"]
    B --> C{"Built-in shell command? (e.g. cd, pwd)"}
    C -- Yes --> D["Shell executes it directly in current session"]
    C -- No --> E["Shell searches directories listed in $PATH"]
    E --> F["Kernel runs the binary (e.g. /usr/bin/ls) with permissions check"]
    F --> G["Output prints to terminal (stdout) or error prints (stderr)"]
```

1. **Parsing:** The shell breaks your input into the command (`ls`), options (`-la`), and arguments (`/var/log`).
2. **Lookup:** If the command is built into Bash (like `cd`), the shell runs it directly because changing directories must affect your current shell session. Otherwise, the shell searches the folders listed in your `$PATH` environment variable (such as `/usr/local/bin` and `/usr/bin`) to find the executable program.
3. **Permission Check & Execution:** The Linux kernel checks whether your user account has read (`r`), write (`w`), or execute (`x`) permission on the target files or directories.
4. **Output:** Standard results appear on screen (`stdout`), while errors appear on standard error (`stderr`).

---

## Important Concepts

### 1. Absolute vs. Relative Paths
Every file in Linux sits inside a single inverted tree starting at `/` (the **root directory**).

| Concept | Meaning | Example | When to Use |
| :--- | :--- | :--- | :--- |
| **Absolute Path** | Full address starting from `/` | `/etc/nginx/nginx.conf` | Scripts, cron jobs, jumping anywhere |
| **Relative Path** | Address starting from your current folder | `./scripts/deploy.sh` or `logs/app.log` | Quick interactive work in current folder |
| **`.` (Single Dot)** | The current directory | `cp /tmp/app.conf .` | Copying a file into your current folder |
| **`..` (Double Dot)** | One directory level up (parent) | `cd ..` | Stepping back up the tree |
| **`~` (Tilde)** | Current user's home directory | `cd ~` (e.g. `/home/ubuntu`) | Returning home quickly |
| **`-` (Dash)** | Previous working directory | `cd -` | Toggling between two folders |

### 2. Hidden Files
In Linux, any file or directory whose name starts with a dot (`.`) is hidden by default (for example, `.bashrc`, `.ssh`, `.env`). Standard `ls` hides them so your workspace stays uncluttered, while `ls -a` reveals them.

### 3. Standard File Viewing Strategy
Never open a 5 GB log file with `cat`. Choose the tool based on file size:
- **Small configs (under 100 lines):** `cat`
- **Top or bottom of a file / live logs:** `head`, `tail`, `tail -f`
- **Large files you want to scroll and search safely:** `less` (loads pages on demand without reading the entire file into RAM at once).

---

## Practical Linux Commands

> **Permissions Note:** Most navigation, file reading, and search commands run as a **normal user** on files you own or have read access to. However, reading protected system logs (like `/var/log/secure` or `/var/log/auth.log`), editing `/etc/` configs, or searching restricted directories (like `/root`) requires `sudo`.

### Navigation Commands

#### `pwd` (Print Working Directory)
Shows the full path of your current location.
- **Permissions:** Normal user.
- **Important option:** `-P` resolves symbolic links to show the real physical path.

```bash
$ pwd
/home/ubuntu/deployments
```
*Output meaning:* You are currently inside the `deployments` folder inside `ubuntu`'s home directory.

#### `cd` (Change Directory)
Moves your terminal session to another folder.
- **Permissions:** Normal user (requires execute `x` permission on the target directory).

```bash
$ cd /var/log
$ pwd
/var/log

$ cd -
/home/ubuntu/deployments

$ cd ~
$ pwd
/home/ubuntu
```
*Output meaning:* `cd /var/log` jumps to the system log folder; `cd -` jumps back to the previous folder; `cd ~` (or simply `cd` with no arguments) returns to your home directory.

#### `ls` (List Directory Contents)
Displays files and subdirectories.
- **Permissions:** Normal user (requires read `r` permission on the directory).
- **Important options:**
  - `-l`: Long listing (permissions, owner, group, size, timestamp).
  - `-a`: Show hidden files starting with `.` (use `-A` to omit `.` and `..`).
  - `-h`: Human-readable file sizes (`KB`, `MB`, `GB`) when paired with `-l`.
  - `-t`: Sort by modification time (newest first).
  - `-r`: Reverse sort order (great as `ls -ltr` to put the newest files at the bottom).

```bash
$ ls -lh /var/log/nginx
total 24K
-rw-r----- 1 www-data adm  18K Nov 26 14:20 access.log
-rw-r----- 1 www-data adm 4.2K Nov 26 14:15 error.log
```
*Output meaning:* `access.log` is `18K`, owned by user `www-data` and group `adm`, last modified Nov 26 at 14:20. On RHEL/Rocky Linux, the Nginx log owner is typically `nginx` instead of `www-data`.

---

### File and Directory Operations

#### `mkdir` (Make Directory)
Creates new directories.
- **Permissions:** Normal user in writable paths; `sudo` in system paths like `/opt` or `/etc`.
- **Important option:** `-p` creates missing parent directories automatically and does not fail if the directory already exists.

```bash
$ mkdir -p ~/app/releases/v1.2
$ ls -ld ~/app/releases/v1.2
drwxr-xr-x 2 ubuntu ubuntu 4096 Nov 26 14:25 /home/ubuntu/app/releases/v1.2
```
*Output meaning:* Created `app`, `releases`, and `v1.2` in a single command. The leading `d` confirms it is a directory.

#### `touch`
Creates an empty file if it does not exist, or updates its last-modified timestamp if it already exists.
- **Permissions:** Normal user (in writable directories).

```bash
$ touch ~/app/releases/v1.2/.env
$ ls -la ~/app/releases/v1.2
total 8
drwxr-xr-x 2 ubuntu ubuntu 4096 Nov 26 14:26 .
drwxr-xr-x 3 ubuntu ubuntu 4096 Nov 26 14:25 ..
-rw-r--r-- 1 ubuntu ubuntu    0 Nov 26 14:26 .env
```
*Output meaning:* Created a `0`-byte hidden `.env` file ready for configuration.

#### `cp` (Copy Files and Directories)
Duplicates files or folders from source to destination.
- **Permissions:** Normal user (needs read access on source, write access on destination).
- **Important options:**
  - `-r` (or `-R`): Recursive copy (mandatory for directories).
  - `-p`: Preserve timestamps, permissions, and ownership (where allowed).
  - `-a`: Archive mode (recursive + preserves attributes and symlinks; ideal for backups).
  - `-i`: Interactive prompt before overwriting an existing file.

```bash
$ sudo cp -p /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
$ ls -l /etc/nginx/nginx.conf*
-rw-r--r-- 1 root root 1445 Oct 10 09:00 /etc/nginx/nginx.conf
-rw-r--r-- 1 root root 1445 Oct 10 09:00 /etc/nginx/nginx.conf.bak
```
*Output meaning:* Created an exact backup copy with the original timestamp (`Oct 10 09:00`) and permissions preserved. Notice `sudo` was used because `/etc/nginx` is owned by `root`.

#### `mv` (Move or Rename)
Moves files/directories to another location or renames them in place.
- **Permissions:** Normal user in writable paths; `sudo` in system directories.
- **Important options:** `-i` (prompt before overwrite), `-n` (never overwrite existing files), `-v` (verbose output).

```bash
$ mv -v draft-config.yml production-config.yml
renamed 'draft-config.yml' -> 'production-config.yml'
```
*Output meaning:* The file was renamed without copying data blocks on the same filesystem.

#### `rm` (Remove Files and Directories)
Permanently deletes files or folders. **There is no Trash/Recycle Bin in the Linux CLI.**
- **Permissions:** Normal user for owned directories; `sudo` for system paths.
- **Important options:**
  - `-i`: Ask confirmation before deleting each file.
  - `-r`: Recursively delete directories and everything inside them.
  - `-f`: Force deletion without prompting (use with extreme caution).

```bash
$ rm -i old-backup.tar.gz
rm: remove regular file 'old-backup.tar.gz'? y
```
*Output meaning:* Because `-i` was passed, `rm` paused for explicit confirmation (`y`) before permanently unlinking the file.

---

### Viewing and Inspecting File Contents

#### `cat` (Concatenate)
Prints the entire contents of small files to the screen, or combines multiple files.
- **Permissions:** Normal user (or `sudo` for restricted files).
- **Important options:** `-n` (number all lines), `-A` (reveal hidden tabs `^I` and line endings `$`, useful for debugging broken scripts).

```bash
$ cat -n /etc/hosts
     1	127.0.0.1 localhost
     2	127.0.1.1 web-prod-01
```
*Output meaning:* Displays every line with line numbers.

#### `head` and `tail`
`head` shows the beginning of a file; `tail` shows the end (both default to 10 lines).
- **Permissions:** Normal user (or `sudo` for system logs).
- **Important options:**
  - `-n 25`: Show 25 lines instead of 10.
  - `tail -f`: Follow the file in real time as new lines are appended (press `Ctrl+C` to stop).
  - `tail -F`: Follow by filename, automatically reopening if the log rotates (best for production logs).

```bash
$ sudo tail -n 3 /var/log/syslog
Nov 26 14:30:01 web-prod-01 CRON[1842]: (root) CMD (/usr/local/bin/healthcheck.sh)
Nov 26 14:31:12 web-prod-01 systemd[1]: Started Nginx HTTP Server.
Nov 26 14:31:15 web-prod-01 sshd[1904]: Accepted publickey for ubuntu from 203.0.113.10 port 54122 ssh2
```
*Distro Difference:*
- **Ubuntu/Debian:** General system logs are in `/var/log/syslog`, and SSH/sudo auth logs are in `/var/log/auth.log`.
- **RHEL/Rocky Linux:** General system logs are in `/var/log/messages`, and SSH/sudo auth logs are in `/var/log/secure`.

#### `less` and `more`
Pagers for reading large files one screen at a time.
- **`less` (Preferred):** Lets you scroll forward and backward (`Space`, `b`, arrow keys), jump to the start (`g`) or end (`G`), and search (`/` followed by pattern, `n` for next match). Press `q` to quit.
- **`more`:** Older pager that mainly scrolls forward (`Space` for next page, `Enter` for next line, `q` to quit). On minimal containers, `more` is sometimes installed when `less` is not.

```bash
$ less /etc/ssh/sshd_config
# Inside less:
# Type /Port and press Enter to jump to the Port setting
# Press q to return to the shell
```

---

### Finding Files and Binaries

#### `find`
Searches live across directory trees in real time using criteria like name, type, size, or age.
- **Permissions:** Normal user (prints `Permission denied` on restricted system folders unless run with `sudo`).
- **Important options:**
  - `-name "*.log"`: Exact/wildcard match (case-sensitive; `-iname` is case-insensitive).
  - `-type f` / `-type d`: Filter for regular files (`f`) or directories (`d`).
  - `-size +100M`: Files larger than 100 MB.
  - `-mtime -2`: Modified within the last 2 days (`+7` means older than 7 days).
  - `-maxdepth 2`: Limit search depth so you don't scan unnecessary subdirectories.

```bash
$ sudo find /var/log -type f -name "*.log" -size +10M
/var/log/nginx/access.log
/var/log/app/worker.log
```
*Output meaning:* Found two regular `.log` files larger than 10 MB under `/var/log`.

#### `locate`
Searches a pre-built index database rather than scanning the live disk, making it nearly instant.
- **Permissions:** Normal user (only displays paths the user is allowed to see).
- **Important options:** `-i` (case-insensitive), `-c` (count matches only).
- **Distro & Package Differences:** `locate` is often not installed by default on minimal cloud images.
  - **Ubuntu (22.04+) / Debian (12+) / RHEL 9+ / Rocky 9+:** Uses `plocate` (faster replacement). Install with `sudo apt install plocate` or `sudo dnf install plocate`.
  - **Older Ubuntu/RHEL 8:** Uses `mlocate`.
  - Run `sudo updatedb` if you just created a file and `locate` does not show it yet.

```bash
$ locate -i nginx.conf
/etc/nginx/nginx.conf
/usr/share/doc/nginx/examples/nginx.conf
```

#### `which`
Shows the exact executable path in `$PATH` that will run if you type a command.
- **Permissions:** Normal user.
- **Distro Difference:** On RHEL/Rocky Linux, `which` is an external binary (sometimes missing on ultra-minimal container images; `command -v` is the built-in POSIX alternative that works everywhere). On Ubuntu/Debian, `which` is included via `debianutils`.

```bash
$ which python3
/usr/bin/python3
```
*Output meaning:* Running `python3` invokes `/usr/bin/python3`.

#### `whereis`
Locates the binary, source files (if present), and manual pages for a command.
- **Permissions:** Normal user.
- **Important options:** `-b` (binaries only), `-m` (man pages only).

```bash
$ whereis nginx
nginx: /usr/sbin/nginx /etc/nginx /usr/share/nginx /usr/share/man/man8/nginx.8.gz
```
*Output meaning:* Shows the binary (`/usr/sbin/nginx`), configuration directory (`/etc/nginx`), data directory (`/usr/share/nginx`), and manual page.

---

### Getting Built-In Help

#### `--help`
A flag supported by almost all Linux commands for a quick syntax summary and option list.
- **Permissions:** Normal user.

```bash
$ mkdir --help | head -n 5
Usage: mkdir [OPTION]... DIRECTORY...
Create the DIRECTORY(ies), if they do not already exist.

Mandatory arguments to long options are mandatory for short options too.
  -m, --mode=MODE   set file mode (as in chmod), not a=rwx - umask
```

#### `man` (Manual Pages)
Opens the complete reference manual for a command, config file format, or system call.
- **Permissions:** Normal user.
- **Important options:**
  - `man -k keyword` (or `apropos keyword`): Search man page descriptions when you forget a command name.
  - `man 5 passwd`: View section 5 (file formats) instead of section 1 (user commands).
- **Distro Difference:** Cloud/Docker images (especially minimal Ubuntu/RHEL container images) sometimes strip man pages to save disk space. On Ubuntu, install `man-db` (or run `unminimize` on minimal images if needed); on RHEL/Rocky, install `man-db` and `man-pages`.

```bash
$ man -k "copy files"
cp (1)               - copy files and directories
install (1)          - copy files and set attributes
scp (1)              - OpenSSH secure file copy
```

#### `info`
Displays GNU Texinfo documentation, which is often more detailed and hyperlinked than `man` pages (for example, `info coreutils`).
- **Permissions:** Normal user.
- **Distro Note:** The `info` package is not always pre-installed on minimal RHEL/Rocky or Ubuntu cloud instances (`sudo apt install info` or `sudo dnf install info`). Navigation: `Enter` follows links, `u` goes up a node, `q` quits.

---

## Real-World DevOps Use Cases

### Scenario 1: Debugging an Out-of-Disk Alert on an AWS EC2 Production Server
Your CloudWatch or Prometheus alert fires: `/var` disk utilization on an EC2 instance hit 95%.
1. Connect via SSH and inspect log directories:
   ```bash
   cd /var/log
   ls -lhS
   ```
2. Find any file larger than 200 MB across `/var` modified in the last 7 days:
   ```bash
   sudo find /var -type f -size +200M -mtime -7
   ```
3. Before deleting a giant application log (say `/var/log/app/debug.log`), inspect the last 50 lines with `sudo tail -n 50 /var/log/app/debug.log` to capture the root-cause stack trace.
4. Instead of `rm` on a log file currently held open by a running service (which leaves disk space locked until the process restarts), verify or rotate properly, or safely archive older rotated logs (`*.gz`) after confirming retention policies.

### Scenario 2: Verifying Configuration Drift and Live Deployments on a Web Server
After a CI/CD pipeline deploys an updated Nginx configuration to a fleet of Rocky Linux / Ubuntu servers, HTTP 502 errors appear.
1. Locate the Nginx binary and configuration path quickly:
   ```bash
   which nginx
   whereis nginx
   ```
2. Compare or back up the active configuration before rolling back:
   ```bash
   cd /etc/nginx
   ls -la conf.d/
   sudo cp -p conf.d/api.conf conf.d/api.conf.broken
   ```
3. Inspect the config cleanly with line numbers and hidden characters checked:
   ```bash
   less -N conf.d/api.conf
   ```
4. Watch live error logs in real time while sending a test request from another terminal:
   ```bash
   sudo tail -F /var/log/nginx/error.log
   ```

---

## Troubleshooting

| Symptom / Error | Why It Happens | How to Investigate & Fix Safely |
| :--- | :--- | :--- |
| `Permission denied` when running `ls`, `cat`, or `find` | Your normal user lacks read (`r`) or execute (`x`) permission on a system file or folder. | Check ownership with `ls -ld <path>`. Re-run read-only inspection with `sudo` if authorized (e.g., `sudo tail /var/log/secure`). Never `chmod 777` a system file to "fix" access. |
| `No such file or directory` | Typo in path, wrong working directory, or relative vs. absolute path confusion. | Run `pwd` to confirm where you are, then use `ls` or Tab-completion to verify exact spelling and case (Linux filenames are case-sensitive). |
| `command not found` for `locate`, `info`, or `which` | Minimal cloud/container images omit non-essential packages, or the binary is not in `$PATH`. | Check with `command -v <cmd>`. Install the package if appropriate (`sudo apt install plocate` or `sudo dnf install plocate`), or use `find` / `--help` instead. |
| `locate` does not show a newly created file | The `locate` database updates on a daily timer/cron job, not instantaneously. | Run `sudo updatedb` to refresh the index, or use `find /path -name "filename"` for live disk results. |
| Disk stays full even after running `rm` on a big log | A running service still holds an open file descriptor to the deleted file. | Never delete active logs with `rm`. Truncate safely (`sudo truncate -s 0 /path/to/log` if approved) or configure `logrotate` and reload/restart the service gracefully. |
| Terminal freezes or prints garbage characters after `cat` | `cat` was run on a binary file (like a `.gz`, `.tar`, or compiled executable). | Press `Ctrl+C`, then type `reset` and press `Enter` to restore terminal formatting. Use `file <filename>` before viewing unknown files. |

---

## Best Practices

1. **Always double-check `pwd` and arguments before running `rm`:** A stray space like `rm -rf / tmp/old` instead of `rm -rf /tmp/old` is catastrophic. Even safer: `cd` into the parent directory or list targets with `ls` first (`ls *.log`), then run `rm` on the verified pattern.
2. **Never use `chmod 777` or log in permanently as `root`:** Stay as a normal user and use `sudo` only for specific administrative commands so actions are audited and mistakes stay contained.
3. **Use `less` or `tail` instead of `cat` on unknown or large files:** Printing gigabytes of logs over SSH can saturate your terminal and slow down production troubleshooting.
4. **Always make a timestamped backup before editing configs:** Run `sudo cp -p file.conf file.conf.bak` before touching `/etc/` files so rollback takes two seconds.
5. **Quote filenames with spaces or special characters:** Always write `rm "my file.txt"` or `find /data -name "*.log"` so the shell doesn't expand wildcards prematurely.
6. **Prefer `tail -F` over `tail -f` in production:** Log rotation tools rename and recreate log files automatically; `-F` tracks the filename across rotations while `-f` gets stuck on the old rotated file.

---

## Interview Preparation

**Q1. What is the difference between `find` and `locate`?**
> **Answer:** `find` searches the live filesystem directly in real time, supporting rich filters like file size (`-size`), modification time (`-mtime`), and permissions, making it slower on huge disks but always 100% up to date. `locate` searches a pre-built database index, so it returns results almost instantly, but it may miss files created after the last `updatedb` run and cannot filter deeply by metadata like file size.

**Q2. What is the difference between `which` and `whereis`?**
> **Answer:** `which` searches only the directories in your `$PATH` environment variable to show the single executable that will run when you type a command. `whereis` searches standard binary, source, and manual page locations to show the executable, config/source paths if applicable, and `man` page paths—even for system binaries in `/sbin` that might not be in a normal user's `$PATH`.

**Q3. Why should you prefer `less` over `cat` or `more` on a production server?**
> **Answer:** `cat` dumps the entire file at once, which can freeze your terminal or flood SSH bandwidth on multi-gigabyte logs. `more` mainly scrolls forward. `less` loads only the visible portion of the file on demand, supports backward/forward scrolling, and allows fast text searching (`/pattern`) without risking memory spikes.

**Q4. (Scenario) You ran `rm /var/log/app/huge.log` to free up disk space on an EC2 server, but `df -h` still shows the disk at 98% full. Why did this happen and what should you have done?**
> **Answer:** If the application still has `huge.log` open, Linux unlinks the directory entry (so `ls` no longer sees it), but the kernel does not free the disk blocks until the process closes the file descriptor. To free the space, the service must be reloaded/restarted gracefully. In production, instead of running `rm` on an active log, you should use `logrotate` or inspect/truncate safely (`truncate -s 0`) according to change-management rules.

**Q5. (Scenario) A developer says "I ran `nginx` in my terminal and got `command not found`, even though Nginx is installed." How do you investigate using basic commands?**
> **Answer:** First check `which nginx` or `command -v nginx` to verify whether it is in the user's `$PATH`. Next, run `whereis nginx`—on many Linux systems, `nginx` is installed in `/usr/sbin/nginx`, and `/usr/sbin` may not be in a non-root user's `$PATH`. Verify the binary permissions with `ls -l /usr/sbin/nginx` and run it with `sudo` if administrative privileges are required.

---

## Quick Revision

### Key Takeaways
- Linux servers are managed via text shells without a GUI; navigation and file commands are your primary interface.
- Know your location (`pwd`), inspect safely (`ls -lh`, `less`, `tail -F`), and back up before modifying (`cp -p`).
- Remember that `rm` is permanent and has no Recycle Bin.
- Distro differences matter: `/var/log/syslog` & `auth.log` (Ubuntu/Debian) vs. `/var/log/messages` & `secure` (RHEL/Rocky), and `plocate`/`man-db` may need manual installation on minimal cloud images.

### Essential Commands Cheat Sheet

| Category | Command | Common Example | Purpose |
| :--- | :--- | :--- | :--- |
| **Navigation** | `pwd` | `pwd` | Print current full directory path |
| **Navigation** | `cd` | `cd /var/log` / `cd -` | Change directory / toggle previous |
| **Navigation** | `ls` | `ls -lhrt` | List files with sizes, sorted newest at bottom |
| **Files** | `mkdir` | `mkdir -p app/v1/logs` | Create nested directories safely |
| **Files** | `touch` | `touch .env` | Create empty file or update timestamp |
| **Files** | `cp` | `cp -a src/ dest/` | Copy files/folders preserving attributes |
| **Files** | `mv` | `mv old.conf new.conf` | Move or rename files/directories |
| **Files** | `rm` | `rm -i file.txt` | Permanently delete (with prompt) |
| **Viewing** | `cat` | `cat -n config.yml` | Print small files with line numbers |
| **Viewing** | `head` / `tail` | `tail -n 50 -F app.log` | View start/end or stream rotating logs |
| **Viewing** | `less` | `less /var/log/syslog` | Scroll & search large files safely |
| **Viewing** | `more` | `more README.txt` | Basic forward-only pager |
| **Finding** | `find` | `find /var -type f -size +100M` | Live disk search by name, type, size, age |
| **Finding** | `locate` | `locate -i nginx.conf` | Instant indexed search (`updatedb` to refresh) |
| **Finding** | `which` | `which python3` | Find executable path inside `$PATH` |
| **Finding** | `whereis` | `whereis nginx` | Find binary, source, and man pages |
| **Help** | `--help` | `cp --help` | Quick CLI syntax and flag reference |
| **Help** | `man` | `man 5 crontab` / `man -k cron` | Read full manual or search descriptions |
| **Help** | `info` | `info coreutils` | Read detailed GNU hyperlinked docs |

### What to Remember for Actual DevOps Work
- Check `pwd` before destructive actions, use `cp -p` before editing configs, use `less` or `tail -F` for logs, and always distinguish Ubuntu/Debian paths and packages from RHEL/Rocky Linux.
