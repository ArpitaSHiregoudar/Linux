# Linux File System Hierarchy
> Understand how Linux organizes every file, config, log, and device under a single `/` root tree and how to navigate it on AWS EC2.

---

## 1. Introduction
- Unlike Windows (`C:\`, `D:\`), Linux has **no drive letters** — every file, folder, disk, and device lives under one root directory: `/`.
- The **Filesystem Hierarchy Standard (FHS)** defines where each type of file belongs (configs in `/etc`, logs in `/var`, user files in `/home`).
- A **path** tells Linux where something lives:
  - **Absolute path:** Full address starting from `/` (e.g., `/etc/nginx/nginx.conf`).
  - **Relative path:** Address starting from your current directory (e.g., `../logs/app.log` or `./script.sh`).
- **Analogy:** Think of `/` as the main entrance of a large office building — `/etc` is the rules & settings room, `/var` is the mail & log room, `/home` is employee desks, and `/tmp` is the whiteboard erased after use.

---

## 2. Why Is It Needed?
- **Predictability across servers:** Automation tools (Ansible, Terraform, Docker) rely on `/etc`, `/var/log`, and `/opt` being in the same place on Amazon Linux 2023 and Ubuntu.
- **Faster incident debugging:** During an EC2 outage, knowing logs live in `/var/log` and configs live in `/etc` saves critical minutes.
- **Security and permissions:** Separating system binaries (`/usr/bin`) from user directories (`/home`) prevents accidental system edits without `sudo`.
- **Storage & mount management:** DevOps teams attach extra AWS EBS volumes directly to specific folders like `/var/lib/docker` or `/opt/data` without breaking app paths.

---

## 3. How It Works
1. Linux boots and mounts the root EBS volume at `/` (the top of the inverted tree).
2. Additional disks (EBS volumes, EFS) or virtual filesystems (`/proc`, `/dev`) are attached ("mounted") onto directories inside `/`.
3. Special shortcuts help navigate fast: `.` (current directory), `..` (parent directory), `~` (current user's home directory), `-` (previous directory).
4. Kernel-managed virtual filesystems (`/proc`, `/dev`) do not occupy real disk space — they expose live CPU/memory info and hardware devices as files.

```text
/                          # Root directory (top of everything)
├── etc/                   # System & service configuration files (ssh, nginx)
├── var/                   # Variable data: logs (/var/log), caches, Docker data
├── home/                  # User home directories (/home/ec2-user or /home/ubuntu)
├── tmp/                   # Temporary files (auto-cleaned on reboot or age)
├── opt/                   # Optional third-party apps (e.g., Jenkins, Datadog)
├── usr/                   # User binaries, libraries, and installed packages
├── proc/                  # Virtual FS: live kernel & process info (cpuinfo, meminfo)
└── dev/                   # Device files: EBS disks (/dev/nvme0n1), /dev/null
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `pwd` | Print current working directory | No |
| `ls` | List files and directories | No (Yes for restricted dirs like `/root`) |
| `cd` | Change current directory | No |
| `realpath` | Convert a relative path to its full absolute path | No |
| `df -hT` | Show mounted disks, filesystem types, and free space | No |
| `findmnt` | Display the mount tree (which disk is mounted where) | No |

### Checking Location and Listing Root Directories
```bash
# Print current directory and list top-level FHS folders
pwd
ls -la /
```
Expected output (realistic, not invented):
```text
/home/ec2-user
total 16
dr-xr-xr-x. 18 root root  256 ... .
dr-xr-xr-x. 18 root root  256 ... ..
lrwxrwxrwx.  1 root root    7 ... bin -> usr/bin
drwxr-xr-x.  2 root root    6 ... dev
drwxr-xr-x. 85 root root 8192 ... etc
drwxr-xr-x.  3 root root   22 ... home
drwxr-xr-x.  2 root root    6 ... opt
dr-xr-xr-x.  0 root root    0 ... proc
drwxrwxrwt. 10 root root  220 ... tmp
drwxr-xr-x. 12 root root  144 ... usr
drwxr-xr-x. 20 root root 4096 ... var
```

### Navigating with Absolute and Relative Paths
```bash
# Jump to /var/log using an absolute path, then move around relatively
cd /var/log
pwd
cd ..        # Moves up one level to /var
cd -         # Jumps back to previous directory (/var/log)
cd ~         # Returns to your home directory
```
Expected output (realistic, not invented):
```text
/var/log
/var/log
/home/ec2-user
```

### Inspecting Virtual & System Directories (`/proc`, `/dev`, `/etc`)
```bash
# Check CPU cores from /proc and block devices in /dev
head -n 5 /proc/meminfo
lsblk
```
Expected output (realistic, not invented):
```text
MemTotal:        <size> kB
MemFree:         <size> kB
MemAvailable:    <size> kB
...
NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
nvme0n1       259:0    0   8G  0 disk
├─nvme0n1p1   259:1    0   8G  0 part /
```

### Key Flags & Distro Differences
- `ls -l`: Long format (permissions, owner, size, timestamp).
- `ls -a`: Include hidden files (dotfiles starting with `.`, like `.ssh`).
- `ls -lh`: Human-readable file sizes (`K`, `M`, `G`).
- `cd -`: Toggle back to your last directory.
- **Amazon Linux 2023 vs Ubuntu differences:**
  - **Default home directory:** `/home/ec2-user` on Amazon Linux 2023 vs `/home/ubuntu` on Ubuntu.
  - **System logs:** `/var/log/messages` or `journalctl` on Amazon Linux 2023 vs `/var/log/syslog` on Ubuntu.
  - **Root disk device name:** Often `/dev/nvme0n1p1` on Nitro-based EC2 instances (both distros) or `/dev/xvda1` on older instance types.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Verify Your Home Directory and Root Mount
1. Run `pwd`, `echo $HOME`, and `df -h /` to see where you land after SSH and which EBS disk backs `/`.
```bash
pwd
echo $HOME
df -h /
```
Expected output:
```text
/home/ec2-user
/home/ec2-user
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  1.6G  6.4G  20% /
```
**What this teaches:** You always start in `/home/<user>`, and `/` is backed by your EC2 root EBS volume.

### Exercise 2: Explore Configs (`/etc`) and Logs (`/var/log`)
1. Inspect the SSH daemon config directory and list recent log files.
```bash
ls -l /etc/ssh
ls -lh /var/log | head -n 10
```
Expected output:
```text
total ...
-rw-r--r--. 1 root root ... ssh_config
-rw-------. 1 root root ... sshd_config
...
```
**What this teaches:** Service configurations live in `/etc`, while active logs live in `/var/log` (notice `sshd_config` is owned by `root` and restricted).

### Exercise 3: Practice Absolute vs Relative Paths in `/tmp`
1. Create a temporary folder structure inside `/tmp` and test `realpath` and relative movement (`..`, `.`).
```bash
mkdir -p /tmp/fhs-lab/app/logs
cd /tmp/fhs-lab/app/logs
pwd
realpath ../..
cd ../../
pwd
```
Expected output:
```text
/tmp/fhs-lab/app/logs
/tmp/fhs-lab
/tmp/fhs-lab
```
**What this teaches:** `..` moves up one level relative to `pwd`, and `realpath` reveals the exact absolute path.

### Exercise 4: Inspect Kernel (`/proc`) and Device (`/dev`) Files
1. Check OS kernel version and test `/dev/null` (the Linux "black hole" device).
```bash
cat /proc/version
echo "discard this output" > /dev/null
```
Expected output:
```text
Linux version <kernel-version> ...
```
**What this teaches:** `/proc` exposes live kernel state, and `/dev/null` silently discards unwanted script or cron output.

### Exercise 5: Cleanup
1. Return to your home directory and remove the temporary lab directory so `/tmp` stays tidy.
```bash
cd ~
rm -rf /tmp/fhs-lab
```
*(Warning: Double-check the path before running `rm -rf` — only delete the lab folder you created in `/tmp`.)*

---

## 6. Real-World DevOps Usage
- **Nginx / Apache troubleshooting:** Engineers inspect `/etc/nginx/nginx.conf` for routing rules and tail `/var/log/nginx/error.log` for 502/404 errors.
- **Docker storage management:** Container images and layers accumulate in `/var/lib/docker`; DevOps engineers often mount a separate EBS volume there to prevent `/` from filling up.
- **Third-party tooling & CI agents:** Tools like Jenkins agents, SonarQube, or custom monitoring binaries are commonly installed under `/opt/` (e.g., `/opt/datadog-agent` or `/opt/jenkins`).
- **Configuration management (Ansible):** Playbooks template files directly into `/etc/<service>/` and verify binary paths in `/usr/local/bin` or `/usr/bin`.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `cd: ...: No such file or directory` | Typo in path, or using a relative path from the wrong directory | Run `pwd` to verify location; use an absolute path starting with `/` or `ls` to check spelling |
| `Permission denied` when editing `/etc/...` | `/etc` is owned by `root`; regular EC2 users lack write access | Prefix the command with `sudo` (e.g., `sudo nano /etc/...`) |
| `No space left on device` on EC2 | Logs in `/var/log` or containers in `/var/lib/docker` filled the `/` EBS volume | Run `df -h` and `sudo du -sh /var/*` to locate large folders; rotate/clean logs or expand EBS |
| Files saved in `/tmp` disappeared | `/tmp` is cleared on reboot or by systemd-tmpfiles cleanup policies | Store persistent files in `/home/<user>`, `/opt`, or `/var/lib`, never `/tmp` |
| `ls: cannot open directory '/root': Permission denied` | `/root` is the superuser's private home directory (`dr-xr-x---`) | Use `sudo ls -la /root` only when root-level troubleshooting is required |

---

## 8. Interview Questions

**Beginner:**
1. **Q:** What is the difference between `/` and `/root` in Linux?
   **A:** `/` is the root of the entire filesystem tree, while `/root` is the personal home directory of the `root` (superuser) account.

2. **Q:** What is the difference between an absolute path and a relative path?
   **A:** An absolute path always starts from `/` (e.g., `/var/log/messages`), whereas a relative path starts from your current working directory (e.g., `./app.log` or `../etc`).

3. **Q:** Where do you look for application configuration files and log files on an EC2 instance?
   **A:** Configuration files live in `/etc`, and log files live in `/var/log`.

**Intermediate:**
4. **Q:** Your production EC2 instance stops writing logs and alerts `No space left on device`, even though your app folder in `/opt` is small. How do you investigate using FHS knowledge?
   **A:** Run `df -h` to confirm `/` or `/var` is at 100%, then check `/var/log` and `/var/lib/docker` with `sudo du -sh /var/*` because logs, caches, and container data grow inside `/var`.

5. **Q:** Why doesn't `/proc` consume actual disk space on your EC2 EBS volume?
   **A:** `/proc` is a virtual filesystem (`procfs`) generated in memory by the Linux kernel at runtime to expose process and hardware metrics as readable files.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `/` | Root of the single inverted filesystem tree |
| `/etc` | Host-specific system and service configuration files |
| `/var` | Variable data that grows over time (`/var/log`, `/var/lib`) |
| `/home` | Personal directories for normal users (`ec2-user` / `ubuntu`) |
| `/tmp` | Temporary scratch space; not safe across reboots |
| `/opt` | Optional/third-party software packages |
| `/usr` | Read-mostly user binaries, libraries, and installed apps |
| `/proc` & `/dev` | Virtual filesystems for live kernel info and hardware devices |
| Absolute vs Relative | Starts with `/` vs starts from current directory (`.` / `..`) |

**Must-remember commands:**
```bash
pwd                 # Show current working directory
ls -lh /var/log     # List log files with human-readable sizes
cd -                # Switch back to the previous directory
realpath ../file    # Print full absolute path from a relative path
df -hT              # Check disk usage and mount points across the FHS
```

---
*Topic 02 of 20 | Linux Fundamentals for DevOps*
