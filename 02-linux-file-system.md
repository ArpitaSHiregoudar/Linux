# Navigating the Linux Tree: Mastering the File System Hierarchy

The Linux File System Hierarchy is the single, unified inverted-tree structure (`/` at the top) that organizes every file, configuration, log, running process, and hardware device on a Linux machine.

---

## What is it?

Imagine walking into a large, well-organized hospital or corporate office building. Instead of throwing patient records, billing files, pharmacy supplies, and electrical panels into random rooms, every floor has a clear, predictable purpose: Floor 1 is reception, Floor 2 is records, Floor 3 is equipment, and the basement holds power and plumbing. Even if you transfer to a different hospital in another city, you still know where to look first.

In Linux, the **File System Hierarchy** works the same way. Unlike Windows, which splits storage into separate drive letters (`C:\`, `D:\`, `E:\`), Linux places **everything** under a single top-level directory called the **root directory**, written as a forward slash (`/`). Additional disks, USB drives, or cloud volumes (like AWS EBS volumes) are attached ("mounted") as folders inside this single tree.

### Key Technical Terms

- **Root Directory (`/`):** The starting point and top of the entire Linux directory tree. Every path on the system begins here. (Do not confuse `/` with `/root`, which is the personal home folder of the administrator user.)
- **FHS (Filesystem Hierarchy Standard):** A standardized blueprint maintained by the Linux Foundation that defines which directories exist under `/` and what kind of files belong in each one.
- **Mount Point:** An empty directory where an extra disk, partition, or network share is attached so its files appear seamlessly inside the `/` tree.
- **Path:** The address of a file or directory (for example, `/etc/ssh/sshd_config`).
- **Virtual File System:** Special directories (such as `/proc` and `/sys`) whose contents do not sit on your hard drive. Instead, the Linux kernel generates them live in memory so you can read system status like normal files.

---

## Why is it needed?

Before standardization, different Unix systems placed configuration files, user binaries, and logs in different folders. Software installers broke frequently, and administrators wasted time hunting for basic files.

The **FHS** solves that problem by enforcing predictability across distributions (Ubuntu, Debian, RHEL, Rocky Linux, Amazon Linux):

- **Predictable Troubleshooting at 2 AM:** When an Nginx web server fails in production, a DevOps engineer immediately knows to check `/etc/nginx/` for configs and `/var/log/nginx/` for error logs—regardless of which cloud or Linux distribution is running.
- **Automation & Infrastructure as Code (IaC):** Tools like Ansible, Terraform user-data scripts, and Dockerfiles rely on standard paths (like `/etc`, `/opt`, and `/var`) so the same automation script works across hundreds of servers.
- **Disk & Security Isolation:** Separating user data (`/home`), logs (`/var`), temporary files (`/tmp`), and system configs (`/etc`) allows engineers to mount them on separate disks (EBS volumes) with different backup schedules, quotas, and security permissions.
- **Package Management Compatibility:** `apt` (Ubuntu/Debian) and `dnf`/`yum` (RHEL/Rocky Linux) install software cleanly into `/usr`, `/etc`, and `/var` without overwriting each other's files.

---

## How does it work?

Linux builds its unified directory tree step by step during boot and mounts virtual and physical storage into place:

1. **Kernel Mounts Root (`/`):** When the server boots, the Linux kernel mounts the root filesystem (`/`) from the primary disk (for example, `/dev/nvme0n1p1` on AWS EC2).
2. **Virtual Filesystems Attach:** The kernel mounts in-memory filesystems like `/proc` (processes and kernel info), `/sys` (hardware/kernel tuning), and `/dev` (device interfaces) so tools and admins can interact with hardware and memory using standard file commands.
3. **Additional Disks Mount to Directories:** Entries in `/etc/fstab` attach separate partitions or cloud disks—such as mounting a high-capacity AWS EBS volume onto `/var/log` or `/opt/data`.
4. **Everything Is Treated as a File:** Whether your application reads a text config in `/etc`, writes logs to `/var/log`, reads random bytes from `/dev/urandom`, or checks CPU load in `/proc/loadavg`, the kernel uses the same basic interface (`open`, `read`, `write`, `close`).

```mermaid
flowchart TD
    root["/ (Root Directory)"]
    etc["/etc (System Configs)"]
    var["/var (Logs, Cache, Variable Data)"]
    home["/home (Normal Users)"]
    tmp["/tmp (Temporary Files)"]
    opt["/opt (Third-Party / Custom Apps)"]
    usr["/usr (Installed Programs & Libraries)"]
    proc["/proc (Live Kernel & Process Info)"]
    dev["/dev (Hardware & Virtual Devices)"]
    ebs["Mounted AWS EBS Volume (/var/log or /data)"]

    root --> etc
    root --> var
    root --> home
    root --> tmp
    root --> opt
    root --> usr
    root --> proc
    root --> dev
    var -. "mount point" .-> ebs
```

---

## Important Concepts

### 1. Core FHS Directories You Must Know

| Directory | Purpose | Real-World Examples | Needs `sudo` to Modify? |
| :--- | :--- | :--- | :--- |
| `/` | Top of the entire filesystem tree | Contains all other directories | Yes (`root`) |
| `/etc` | Host-specific system & service configuration files (mostly plain text) | `/etc/fstab`, `/etc/ssh/sshd_config`, `/etc/hosts` | Yes |
| `/var` | Variable data that grows and changes over time | `/var/log/` (logs), `/var/lib/docker/` (containers), `/var/cache/` | Usually Yes |
| `/home` | Personal directories for regular users | `/home/ubuntu`, `/home/ec2-user` | No (for your own folder) |
| `/root` | Home directory for the `root` superuser (separate from `/home`) | `/root/.ssh/` | Yes |
| `/tmp` | Temporary scratch space for apps and users (often cleared on reboot) | Installer temp files, session sockets | No (sticky bit protects owners) |
| `/opt` | Optional add-on or third-party vendor applications | `/opt/datadog-agent/`, `/opt/tomcat/` | Yes |
| `/usr` | User utilities, installed packages, shared libraries, and documentation | `/usr/bin/`, `/usr/sbin/`, `/usr/lib/`, `/usr/local/bin/` | Yes |
| `/proc` | Virtual filesystem exposing running processes & kernel parameters | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/1234/` | Read-only (mostly); tuning needs `root` |
| `/dev` | Device files representing physical and virtual hardware | `/dev/nvme0n1`, `/dev/sda`, `/dev/null`, `/dev/urandom` | Yes (for raw disks) |

> **Distribution Note on `/bin` and `/sbin`:** On modern Ubuntu/Debian and RHEL/Rocky Linux systems, `/bin` and `/sbin` are symbolic links (shortcuts) pointing to `/usr/bin` and `/usr/sbin`. Regular user commands live in `/usr/bin`, while admin/system commands (like `fdisk` or `iptables`) live in `/usr/sbin`.

---

### 2. Absolute vs. Relative Paths

Every location in Linux can be written in two ways:

- **Absolute Path:** Always starts with `/` and traces the exact route from the root directory. It works the same **no matter what directory you are currently inside**.
  - Example: `/var/log/nginx/error.log`
- **Relative Path:** Starts from your **current working directory** (never begins with `/`). It uses special shorthand symbols:
  - `.` means **current directory**
  - `..` means **parent directory** (one level up)
  - `~` means **your home directory** (e.g., `/home/ubuntu`)

| Scenario (Current directory: `/home/ubuntu`) | Absolute Path | Relative Path |
| :--- | :--- | :--- |
| Go to your `scripts` folder | `/home/ubuntu/scripts` | `scripts` or `./scripts` |
| Go to `/var/log` | `/var/log` | `../../var/log` |
| Run a script in your current folder | `/home/ubuntu/deploy.sh` | `./deploy.sh` |

**DevOps Rule of Thumb:** Always use **absolute paths** inside cron jobs, systemd service files, and automation scripts. Relative paths break easily when scripts are triggered from a different working directory.

---

### 3. The "Everything Is a File" Philosophy

One of Linux's greatest design strengths is treating almost every resource as a file stream. Even things that are not stored on a hard drive can be read or written with ordinary commands like `cat`, `ls`, or `tail`.

| File Type | Symbol in `ls -l` | What It Actually Is | Practical Example |
| :--- | :--- | :--- | :--- |
| Regular file | `-` | Text, config, binary, or log data on disk | `/etc/hosts` |
| Directory | `d` | A folder containing mappings to other files | `/var/log` |
| Symbolic link | `l` | A shortcut pointing to another path | `/bin -> usr/bin` |
| Block device | `b` | Storage hardware that reads/writes in blocks | `/dev/nvme0n1` (AWS EBS disk) |
| Character device | `c` | Streams data character-by-character | `/dev/null` (black hole), `/dev/tty` |
| Named pipe / Socket | `p` / `s` | Inter-process communication channels | `/run/docker.sock` |

Because hardware and kernel stats appear as files, you can discard noisy script output by redirecting it to `/dev/null`, or inspect system memory by reading `/proc/meminfo`.

---

## Practical Linux Commands

### 1. `pwd` and `cd` — Check Location and Navigate

- **Permissions:** Normal user (unless entering a restricted folder like `/root` or `/var/log/audit`, which requires `sudo` or root).
- **Syntax:** `pwd` | `cd [target_directory]`

```bash
pwd
cd /var/log
pwd
cd -
```

**Expected Output:**
```text
/home/ubuntu
/var/log
/home/ubuntu
```

- **What it means:** `pwd` prints your current working directory. `cd /var/log` moves you using an absolute path. `cd -` jumps right back to the previous directory (`/home/ubuntu`), which saves huge amounts of time during debugging.

---

### 2. `ls` — Inspect Directory Contents and File Types

- **Permissions:** Normal user (for readable directories); `sudo` for restricted directories like `/root`.
- **Important options:**
  - `-l`: Long listing (permissions, owner, size, timestamp, file type indicator in column 1)
  - `-a`: Show hidden files (files starting with `.`, like `.bashrc` or `.ssh`)
  - `-h`: Human-readable sizes (`K`, `M`, `G`)

```bash
ls -lah /
```

**Expected Output:**
```text
total 64K
dr-xr-xr-x  20 root root 4.0K Nov 26 10:12 .
dr-xr-xr-x  20 root root 4.0K Nov 26 10:12 ..
lrwxrwxrwx   1 root root    7 Aug 10 08:00 bin -> usr/bin
drwxr-xr-x  94 root root 4.0K Nov 26 10:15 etc
drwxr-xr-x   3 root root 4.0K Nov 26 10:12 home
drwxrwxrwt  10 root root 4.0K Nov 26 11:02 tmp
drwxr-xr-x  14 root root 4.0K Aug 10 08:02 var
```

- **What it means:**
  - Notice `l` on `bin -> usr/bin` (a symbolic link).
  - Notice `drwxrwxrwt` on `/tmp`: the final `t` is the **sticky bit**, meaning any user can create files inside `/tmp`, but users can only delete their *own* files.

---

### 3. `df` and `lsblk` — Check Mounted Filesystems and Disk Devices

- **Permissions:** Normal user (`df -h` and `lsblk` work without `sudo`).
- **Important options:**
  - `df -hT`: Show disk space usage in human-readable format (`-h`) and filesystem type (`-T` like `ext4`, `xfs`, `tmpfs`).
  - `lsblk`: List block devices (`/dev/...`) and where they are mounted.

```bash
df -hT
```

**Expected Output:**
```text
Filesystem     Type      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1 ext4       29G  6.2G   23G  22% /
tmpfs          tmpfs     1.9G     0  1.9G   0% /dev/shm
/dev/nvme1n1   xfs       100G   18G   82G  18% /var/log
```

- **What it means:** The root filesystem `/` is on `/dev/nvme0n1p1` (`ext4`), while a separate 100 GB volume (`/dev/nvme1n1`, formatted as `xfs`) is mounted at `/var/log`. Note that `tmpfs` lives in RAM, not on disk.

```bash
lsblk
```

**Expected Output:**
```text
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0   30G  0 disk
└─nvme0n1p1 259:1    0   29G  0 part /
nvme1n1     259:2    0  100G  0 disk /var/log
```

---

### 4. `du` — Find Which Directory Is Filling Up Disk Space

- **Permissions:** Normal user for owned folders; **`sudo` recommended** when scanning system directories like `/var` so you don't get `Permission denied` errors.
- **Important options:**
  - `-s`: Summary only (don't print every individual file)
  - `-h`: Human-readable sizes
  - `--max-depth=1`: Show totals one level deep

```bash
sudo du -h --max-depth=1 /var
```

**Expected Output:**
```text
1.2G    /var/cache
14G     /var/lib
4.8G    /var/log
20G     /var
```

- **What it means:** `/var` is consuming `20G` total, mostly inside `/var/lib` (`14G`—common on Docker servers) and `/var/log` (`4.8G`).

---

### 5. `cat` and `file` — Inspect Virtual Files and Identify File Types

- **Permissions:** Normal user for `/proc/meminfo` and general files.
- **Usage:** Read live kernel/system info from `/proc` or verify what a file in `/dev` or `/usr/bin` actually is.

```bash
head -n 3 /proc/meminfo
file /dev/null /usr/bin/ls /etc/hosts
```

**Expected Output:**
```text
MemTotal:        8042516 kB
MemFree:         2140320 kB
MemAvailable:    5891204 kB

/dev/null:    character special (1/3)
/usr/bin/ls:  ELF 64-bit LSB pie executable, x86-64
/etc/hosts:   ASCII text
```

- **What it means:** `/proc/meminfo` looks like a text file (`0` bytes on disk) but returns live RAM statistics directly from the kernel. `file` tells you the true nature of each path.

---

### Distribution Differences (Ubuntu/Debian vs. RHEL/Rocky Linux)

While the core FHS tree is shared, key service directories inside `/etc` and `/var/log` differ by distribution family:

| Item | Ubuntu / Debian | RHEL / Rocky Linux / Amazon Linux 2023 |
| :--- | :--- | :--- |
| System authentication & sudo logs | `/var/log/auth.log` | `/var/log/secure` |
| System messages / syslog | `/var/log/syslog` | `/var/log/messages` |
| Apache web server configs & user | `/etc/apache2/` (`www-data`) | `/etc/httpd/` (`apache`) |
| Network interface configuration | `/etc/netplan/*.yaml` | `/etc/NetworkManager/system-connections/` |
| Default EC2 SSH user home | `/home/ubuntu` (or `/home/admin` on Debian) | `/home/ec2-user` (or `/home/rocky`) |
| Default root filesystem type (typical cloud images) | Often `ext4` | Often `xfs` |

---

## Real-World DevOps Use Cases

### Scenario 1: Separating Logs and App Data on AWS EC2 Using EBS Volumes

In production AWS EC2 environments, you should never let application data or runaway logs fill up the root `/` disk. If `/` hits `100%` full, SSH logins can fail, package updates break, and the OS can hang.

**How engineers solve this using FHS:**
1. Keep the OS root volume (`/`) small (e.g., `20–30 GB` GP3 EBS).
2. Attach a dedicated second EBS volume (`/dev/nvme1n1`, e.g., `100 GB`) and mount it at `/var/log` or `/var/lib/docker` (or `/opt/app-data`).
3. Add a persistent mount rule in `/etc/fstab` (using the disk's `UUID` rather than `/dev/nvme...`, because NVMe device names can change across reboots on AWS).
4. Result: Even if an app floods `/var/log` overnight, `/` stays healthy so engineers can SSH in and fix the issue.

### Scenario 2: Deploying Custom Software & Managing Configuration in Production

Suppose your team deploys a monitoring agent (like Datadog or Prometheus Node Exporter) and a Java microservice across 50 EC2 instances using Ansible:

- **Third-party binaries** go under `/opt/node_exporter/` or `/usr/local/bin/` so they never clash with OS packages in `/usr/bin/`.
- **Environment configs** (port numbers, endpoints) go in `/etc/node_exporter/config.yml` because backup agents and config-management tools automatically back up `/etc`.
- **Runtime socket or PID files** go under `/run/` (in-memory) and **logs** go under `/var/log/node_exporter/` where `logrotate` (configured in `/etc/logrotate.d/`) automatically compresses and deletes old logs.
- **Health checks** read `/proc/loadavg` and `/proc/stat` without needing extra kernel drivers, thanks to the "everything is a file" design.

---

## Troubleshooting

### Problem 1: "No space left on device" even though `df -h` shows free space

- **Why it happens:** Either (a) a deleted log file is still held open by a running process (common when someone runs `rm /var/log/app.log` without restarting the app), or (b) the filesystem ran out of **inodes** (file index entries) due to millions of tiny files in `/tmp` or `/var/spool`.
- **How to investigate safely:**
  ```bash
  df -ih                     # Check inode usage (IUse%)
  sudo lsof +L1 /var/log     # Find deleted files still held open by a process
  ```
- **How to fix safely:**
  - Never delete an active log file with `rm` if a service is still writing to it. Instead, truncate it cleanly (requires `sudo` for system logs):
    ```bash
    sudo truncate -s 0 /var/log/app.log
    ```
  - Or reload/restart the service (`sudo systemctl reload nginx`) so it releases the old file handle and opens a fresh log file.
  - Configure `/etc/logrotate.d/` to automate rotation safely.

### Problem 2: Relative Path Breakage in Cron Jobs or Systemd Services

- **Why it happens:** A script works when you run `./backup.sh` inside `/home/ubuntu/scripts`, but fails inside `crontab` with `No such file or directory`. Cron executes with a minimal environment and starts in the user's home directory, not your script folder.
- **How to investigate:** Check `/var/log/syslog` (Ubuntu/Debian) or `/var/log/cron` (RHEL/Rocky) for cron execution errors.
- **How to fix safely:** Replace all relative paths (`./data.txt`, `../logs/`) with explicit **absolute paths** (`/opt/backup/data.txt`, `/var/log/backup/run.log`).

### Problem 3: Wrong Permissions or Lost Ownership in `/etc` or `/tmp`

- **Why it happens:** Someone accidentally changes permissions on `/tmp` (breaking apps that need to create temp files) or edits `/etc/sudoers` directly with syntax errors.
- **How to investigate & fix safely:**
  - Verify `/tmp` permissions: `ls -ld /tmp` must show `drwxrwxrwt` (`1777` with sticky bit). Restore if broken: `sudo chmod 1777 /tmp`.
  - Always edit `/etc/sudoers` using `sudo visudo` (which checks syntax before saving) instead of editing `/etc/sudoers` with a plain text editor.

---

## Best Practices

1. **Mount Separate Volumes for `/var` or App Data in Production:** Isolate rapidly growing directories (`/var/log`, `/var/lib/docker`, database data) onto separate EBS volumes so logs cannot crash the OS root partition `/`.
2. **Never Hardcode `/dev/sdX` or `/dev/nvmeXnY` in `/etc/fstab`:** Device names can shift on cloud reboots. Always use the filesystem `UUID` (`sudo blkid`) in `/etc/fstab`, and test changes with `sudo mount -a` before rebooting.
3. **Respect FHS Boundaries:**
   - Put configs in `/etc` (not `/home` or `/tmp`).
   - Put custom/vendor binaries in `/opt` or `/usr/local/bin` (do not drop custom files into `/usr/bin`, which belongs to the package manager).
   - Never store permanent data in `/tmp` or `/dev/shm`—both can be wiped on reboot.
4. **Security Considerations:**
   - Apply the **Principle of Least Privilege**: restrict sensitive files in `/etc` (like `/etc/shadow` or TLS private keys in `/etc/ssl/private/`) to `root` only.
   - Avoid running services as `root`; create dedicated service accounts (e.g., `nginx`, `www-data`, `prometheus`) that only have write access to their own `/var/log/<service>` or `/var/lib/<service>` folders.
   - Never run `chmod 777` on `/etc`, `/var`, or application directories to "fix" permission errors—diagnose ownership (`chown`) and group access instead.
5. **Avoid Logging In Directly as `root`:** Always log in as a normal user (like `ubuntu` or `ec2-user`) with SSH keys and elevate privileges explicitly with `sudo`.

---

## Interview Preparation

### Q1. What is the difference between `/` and `/root` in Linux?
**Answer:** `/` is the root directory—the top of the entire Linux filesystem hierarchy where all directories, devices, and mount points begin. `/root` is simply the personal home directory of the `root` (superuser) account, kept outside `/home` so the administrator can still log in during recovery even if a separate `/home` partition fails to mount.

### Q2. Why does Linux have both `/usr/bin` and `/usr/local/bin` (or `/opt`)?
**Answer:** `/usr/bin` is managed by the distribution's package manager (`apt` or `dnf`) and holds standard system and installed package binaries. `/usr/local/bin` is reserved for tools compiled or installed manually by the administrator, and `/opt` holds self-contained third-party software packages (such as vendor agents). Keeping them separate prevents OS updates from overwriting custom software.

### Q3. What does "everything is a file" mean in Linux? Give two practical examples.
**Answer:** It means the Linux kernel exposes regular data, directories, hardware devices, network sockets, and live kernel metrics through a uniform file interface (`open`, `read`, `write`, `close`).
- **Example 1:** Reading `/proc/cpuinfo` or `/proc/meminfo` with `cat` displays live CPU and RAM data straight from kernel memory.
- **Example 2:** Writing unwanted command output to `/dev/null` discards it silently using standard file redirection (`command > /dev/null 2>&1`).

### Q4. (Scenario) You SSH into an EC2 server because an application stopped writing data. `df -h` shows `/var` is 100% full, so you delete a 20 GB log file with `sudo rm /var/log/app.log`. However, `df -h` STILL shows 100% used. Why did this happen and how do you fix it?
**Answer:** When a running process still has a file open, `rm` only removes the directory entry (filename); the kernel keeps the actual data blocks allocated on disk until the process closes the file descriptor. To fix it:
1. Find the process holding the deleted file with `sudo lsof +L1 /var/log`.
2. Gracefully reload or restart that service (`sudo systemctl reload <service>` or `restart`) so it closes the deleted descriptor and releases the space.
3. In the future, use `sudo truncate -s 0 /var/log/app.log` or set up `logrotate` instead of `rm` on active logs.

### Q5. (Scenario) A developer complains they cannot create files in `/tmp` even though `df -h` shows 40 GB free on `/`. What are the two most likely filesystem causes you would check?
**Answer:**
1. **Inode exhaustion:** Millions of tiny files used up 100% of available inodes (`df -ih` shows `IUse% = 100%`), preventing new files from being created despite free disk space.
2. **Broken permissions or read-only mount:** Either `/tmp` lost its `1777` (`drwxrwxrwt`) permissions, or the root filesystem encountered a disk error and remounted as read-only (`ro`), which can be verified with `mount | grep ' / '` or `findmnt /`.

---

## Quick Revision

### Key Takeaways
- Linux uses a single inverted tree starting at `/`, governed by the **Filesystem Hierarchy Standard (FHS)**.
- **Absolute paths** start at `/` (always use these in cron, systemd, and automation scripts). **Relative paths** depend on your current location (`.`, `..`).
- **Everything is a file:** configs (`/etc`), logs (`/var/log`), live kernel stats (`/proc`), and devices (`/dev`) all use the same file model.
- Distros share the core FHS layout, though service folders differ slightly (e.g., `/var/log/syslog` on Ubuntu vs. `/var/log/messages` on RHEL/Rocky).

### Important Commands Cheat Sheet

| Command | Purpose | Permission Needed |
| :--- | :--- | :--- |
| `pwd` | Print current working directory | Normal user |
| `cd /path` / `cd -` | Navigate to path / jump to previous folder | Normal user |
| `ls -lah` | List all files, types (`-`, `d`, `l`), and human sizes | Normal user (`sudo` for `/root`) |
| `df -hT` | Check mounted disk usage and filesystem types | Normal user |
| `df -ih` | Check inode usage on mounted filesystems | Normal user |
| `lsblk` | View block storage devices (`/dev/...`) and mount points | Normal user |
| `sudo du -h --max-depth=1 /var` | Find which subdirectory uses the most disk space | `sudo` (for system dirs) |
| `file <path>` | Identify file type (text, binary, symlink, device) | Normal user |
| `sudo lsof +L1 /var/log` | Find deleted files still held open by processes | `sudo` |
| `sudo truncate -s 0 <logfile>` | Safely empty an active log file without deleting its handle | `sudo` (for system logs) |

### What to Remember for Actual DevOps Work
- **Logs & growing data belong in `/var`**—mount `/var/log` or app data on a separate EBS volume in AWS EC2.
- **Configs live in `/etc`**—back up `/etc` and manage it with Ansible/Terraform/GitOps.
- **Never delete active logs with `rm`**—use `logrotate` or `truncate -s 0`.
- **Always use `UUID` in `/etc/fstab`** and verify with `sudo mount -a` before rebooting any production server.
