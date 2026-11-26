# Linux Process Management: Keeping Servers Healthy, Fast, and Under Control

Every running application, script, or background service on a Linux server is a **process**—and knowing how to inspect, prioritize, and safely stop processes is a core survival skill for Linux admins and DevOps engineers.

---

## What is it?

Imagine a restaurant kitchen:
- A **program** (like `/usr/bin/nginx` or `/usr/bin/python3`) is a **recipe book** sitting on a shelf. It does nothing by itself and takes up only disk space.
- A **process** is a **chef actively cooking** that recipe in the kitchen. You can have five chefs cooking the same recipe at the same time—one recipe file on disk, five separate processes running in memory.

In technical terms, a **process** is an active, running instance of a program managed by the Linux kernel. Each process gets its own:
- **PID (Process ID):** A unique tracking number assigned by the kernel (for example, `1428`).
- **PPID (Parent Process ID):** The PID of the parent process that started it.
- **Memory space & file descriptors:** Isolated RAM and open files/network sockets.
- **Owner (UID/GID):** The Linux user account whose permissions the process inherits.
- **Scheduling priority:** How much CPU attention the kernel gives it compared to other processes.

**Process management** is the set of tools and practices used to monitor, control, prioritize, background, and terminate these running processes.

---

## Why is it needed?

On a production Linux server or AWS EC2 instance, hundreds of processes compete for finite **CPU, memory (RAM), and disk/network I/O**. Without process management, a single misbehaving script or memory leak can take down an entire server.

Linux administrators and DevOps engineers rely on process management to:
- **Find resource hogs:** Identify which application is spiking CPU to 100% or eating all available RAM before the Out-Of-Memory (OOM) killer crashes your database.
- **Stop stuck or runaway tasks gracefully:** Shut down hung workers cleanly without corrupting files or dropping active user requests.
- **Keep long-running jobs alive:** Run database exports, log migrations, or deployment scripts without them dying if your SSH session drops.
- **Protect critical services:** Lower the CPU priority of heavy backup or compression jobs so customer-facing APIs stay fast.
- **Clean up broken process trees:** Spot zombie or orphan processes caused by buggy application code.

---

## How does it work?

Linux organizes all processes into a single **process tree** starting from **PID 1** (`systemd` on modern Ubuntu, Debian, RHEL, and Rocky Linux).

1. **Boot & PID 1:** When the Linux kernel finishes booting, it starts **PID 1 (`systemd`)**, which is the ancestor of every user-space process.
2. **Process Creation (`fork` + `exec`):** When a process (the **parent**) needs to run another command, it clones itself (`fork`) to create a **child process** with a new PID and its PPID set to the parent's PID, then loads the new program (`exec`).
3. **CPU Scheduling:** The kernel's scheduler slices CPU time into tiny intervals (milliseconds) and decides which runnable processes get CPU time next, factoring in each process's **niceness/priority**.
4. **Signals (Inter-Process Control):** Admins and the kernel communicate with processes using **signals** (like `SIGTERM` to request a polite shutdown or `SIGKILL` to force-stop immediately).
5. **Exit & Reaping:** When a child process finishes, it returns an exit code to its parent. Once the parent reads that exit code (`wait`), the kernel removes the child from the process table.

```mermaid
flowchart TD
    A["PID 1: systemd (Root Ancestor)"] --> B["PID 812: sshd (SSH Daemon)"]
    A --> C["PID 950: nginx master"]
    B --> D["PID 2104: bash (Your Shell)"]
    D --> E["PID 2450: python3 backup.py"]
    C --> F["PID 951: nginx worker"]
    C --> G["PID 952: nginx worker"]
```

---

## Important Concepts

### 1. Parent, Child, Orphan, and Zombie Processes
- **Parent & Child:** If your `bash` shell (PID `2104`) runs `python3 app.py` (PID `2450`), `bash` is the **parent** (`PPID = 2104`) and `python3` is the **child**.
- **Orphan Process:** A child process whose parent crashed or exited before the child finished. The kernel immediately re-parents the orphan to **PID 1 (`systemd`)**, which safely manages and cleans it up when it finishes. Orphans are usually harmless.
- **Zombie Process (`Z` / `<defunct>`):** A child process that has **already finished running**, but its parent has not yet read its exit status. Think of it like a finished order ticket still pinned to the kitchen board because the manager hasn't checked it off.
  - Zombies use **zero CPU and zero RAM**, only a slot (PID) in the kernel's process table.
  - You **cannot kill a zombie with `kill -9`**—it is already dead! You must fix, signal, or restart its **parent process**.

### 2. Common Process States
When viewing processes in `ps` or `top`, the `STAT` or `S` column shows the current state:

| State | Name | Meaning |
| :--- | :--- | :--- |
| `R` | Running / Runnable | Actively using the CPU or ready in the queue waiting for a CPU core. |
| `S` | Interruptible Sleep | Waiting for an event (like user input, a network packet, or a timer). Most normal daemons sit in `S`. |
| `D` | Uninterruptible Sleep | Waiting directly on hardware/kernel I/O (slow disk, hung NFS mount). Cannot be killed until I/O resolves. |
| `T` | Stopped / Traced | Paused (for example, by pressing `Ctrl+Z` or sending `SIGSTOP`). |
| `Z` | Zombie | Terminated process waiting for its parent to collect its exit status. |

### 3. Essential Linux Signals
Signals are standardized notifications sent to a process via `kill` or `killall`:

| Signal Name | Number | Shortcut / Meaning | Can Process Catch/Ignore It? | When to Use |
| :--- | :---: | :--- | :---: | :--- |
| `SIGHUP` | `1` | Hangup (terminal closed) | Yes | Often tells daemons (like Nginx) to reload config without stopping. |
| `SIGINT` | `2` | `Ctrl+C` Interrupt | Yes | Stop an interactive foreground command cleanly. |
| `SIGTERM` | `15` | Terminate (**default** for `kill`) | Yes | **Always try first.** Lets the app close DB connections and flush logs. |
| `SIGKILL` | `9` | Force Kill | **No** | Last resort when `SIGTERM` fails. Kernel kills it instantly (risks corrupt files). |
| `SIGSTOP` / `SIGCONT` | `19` / `18` | Pause / Resume | No / Yes | Temporarily freeze a runaway process to inspect it, then resume it. |

### 4. Priority & Niceness (`nice` / `renice`)
- Every regular user-space process has a **nice value** from **`-20` (highest priority, least "nice" to others)** to **`+19` (lowest priority, very "nice" to others)**.
- The default nice value is **`0`**.
- **Permission rule:** Normal users can *lower* priority (`0` to `+19`) on their own processes, but only **`sudo`/root** can set negative values (`-1` to `-20`) or change another user's process priority.

### 5. Foreground, Background, `jobs`, and `nohup`
- **Foreground:** The command owns your terminal; you wait until it finishes (or press `Ctrl+C` to stop, `Ctrl+Z` to pause).
- **Background (`&`):** The command runs while giving your shell prompt back, **but it is still tied to your terminal session**. If you close SSH, the terminal sends `SIGHUP`, killing the background job.
- **`nohup` (No Hangup):** Detaches the process from `SIGHUP` so it keeps running even after you log out of SSH.

---

## Practical Linux Commands

### 1. `ps` — Take a Snapshot of Running Processes
`ps` (process status) shows a static snapshot at the exact moment you run it.
- **Permissions:** Normal user (can view processes system-wide by default on standard Linux; killing/inspecting deep `/proc` details of other users requires `sudo`).
- **Distro compatibility:** Identical on Ubuntu/Debian and RHEL/Rocky Linux.

**Common options:**
- `ps aux` (BSD style): `a` = all users, `u` = show owner & CPU/RAM %, `x` = include processes without a terminal (daemons).
- `ps -ef` (UNIX style): `-e` = every process, `-f` = full format (great for seeing **PPID**).
- `ps -eo pid,ppid,stat,ni,cmd`: Custom columns (`ni` = nice value).

```bash
ps aux | head -n 6
```

**Expected output:**
```text
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.3 168940 13240 ?        Ss   08:00   0:04 /sbin/init
root         812  0.0  0.2  15420  9104 ?        Ss   08:00   0:00 sshd: /usr/sbin/sshd -D
www-data    1420  2.4  1.8 245100 72480 ?        S    08:15   1:12 nginx: worker process
ubuntu      2104  0.0  0.1  10240  5120 pts/0    Ss   10:02   0:00 -bash
ubuntu      2450 45.2  8.5 512000 342100 pts/0   R+   10:15   0:45 python3 import_data.py
```

**What this output means:**
- `USER`: Owner of the process (`www-data`, `ubuntu`, `root`).
- `PID`: Process ID (`2450`).
- `%CPU` / `%MEM`: Percentage of one CPU core (can exceed 100% on multi-core servers) and physical RAM used.
- `RSS`: Actual physical memory (in KB) currently held in RAM (`342100` KB ≈ 334 MB).
- `TTY`: `?` means a background daemon with no terminal; `pts/0` means an interactive SSH/terminal session.
- `STAT`: Process state (`R+` = running in foreground process group; `Ss` = sleeping session leader).

---

### 2. `top` — Real-Time Process Monitor
`top` provides a live, auto-refreshing dashboard of CPU, memory, load average, and top processes.
- **Permissions:** Normal user (changing priority `r` or killing other users' processes inside `top` requires launching with `sudo top`).
- **Distro compatibility:** Preinstalled on both Ubuntu/Debian and RHEL/Rocky Linux (`procps` / `procps-ng`).

**Useful interactive keys inside `top`:**
- `P`: Sort by CPU usage | `M`: Sort by Memory usage
- `1`: Toggle per-core CPU breakdown
- `c`: Show full command path/arguments
- `k`: Kill a PID | `r`: Renice a PID
- `q`: Quit

```bash
top -b -n 1 | head -n 12
```
*(Tip: `-b -n 1` runs `top` in batch mode for 1 snapshot—handy for scripts and logs.)*

**Expected output:**
```text
top - 10:18:04 up 14 days,  2:18,  1 user,  load average: 1.85, 1.42, 0.98
Tasks: 128 total,   2 running, 126 sleeping,   0 stopped,   0 zombie
%Cpu(s): 42.1 us,  6.4 sy,  0.0 ni, 49.2 id,  1.8 wa,  0.0 hi,  0.2 si,  0.3 st
MiB Mem :   3920.5 total,    410.2 free,   2180.4 used,   1329.9 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.   1490.8 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   2450 ubuntu    20   0  512000 342100  18400 R  89.4   8.5   2:14.22 python3
   1420 www-data  20   0  245100  72480  14200 S   4.2   1.8   1:18.05 nginx
```

**What the header lines tell you:**
- `load average: 1.85, 1.42, 0.98`: Average runnable + uninterruptible (`D`) processes over 1, 5, and 15 minutes. Compare against your CPU core count (e.g., load `1.85` on a 2-vCPU EC2 instance is ~92% saturated; on an 8-vCPU instance it is lightly loaded).
- `%Cpu(s)`: `us` (user apps), `sy` (kernel), `id` (idle), `wa` (waiting on disk I/O), **`st` (steal time—crucial on AWS EC2 `t3`/`t4g` burstable instances when CPU credits run out or noisy neighbors contend for host CPU)**.
- `avail Mem`: Real memory available for new apps without swapping (includes reclaimable `buff/cache`).

---

### 3. `htop` — Interactive, Color-Coded Process Viewer
`htop` is a friendlier upgrade to `top` with visual CPU/RAM bars, tree view (`F5`), mouse support, search (`F3`), filter (`F4`), and easy signal sending (`F9`).
- **Permissions:** Normal user to view; `sudo htop` to kill or renice other users' processes.
- **Distro installation differences:** Not always preinstalled on minimal cloud images.
  - **Ubuntu / Debian:** `sudo apt update && sudo apt install -y htop`
  - **RHEL / Rocky Linux:** Requires the EPEL repository first:
    ```bash
    sudo dnf install -y epel-release && sudo dnf install -y htop
    ```

```bash
htop
```

**Expected output (visual layout):**
```text
  1  [|||||||||||||||||||||||        68.2%]   Tasks: 128, 340 thr; 2 running
  2  [|||||||||||||                  34.5%]   Load average: 1.85 1.42 0.98
  Mem[||||||||||||||||||||||   2.13G/3.83G]   Uptime: 14 days, 02:18:04
  Swp[                               0K/0K]

    PID USER      PRI  NI  VIRT   RES   SHR S CPU% MEM%   TIME+  Command
   2450 ubuntu     20   0  500M  334M 18.0M R 89.4  8.5  2:14.22 python3 import_data.py
   1420 www-data   20   0  239M 70.8M 13.9M S  4.2  1.8  1:18.05 nginx: worker process
F1Help  F2Setup F3Search F4Filter F5Tree  F6SortBy F7Nice- F8Nice+ F9Kill F10Quit
```

---

### 4. `kill` and `killall` — Sending Signals to Processes
Despite its name, `kill` does not always kill—it sends a **signal** to a PID (default: `SIGTERM` / `15`). `killall` sends a signal to **all processes matching an exact name**.

- **Permissions:** Normal user for your own processes; **`sudo`** required for processes owned by `root` or service users (like `nginx`, `postgres`).
- **Distro differences:**
  - `kill` is a shell builtin / core utility on both Ubuntu/Debian and RHEL/Rocky Linux.
  - `killall` comes from the `psmisc` package, which may be missing on minimal installs:
    - **Ubuntu / Debian:** `sudo apt install -y psmisc`
    - **RHEL / Rocky Linux:** `sudo dnf install -y psmisc`

```bash
# 1. Request a graceful shutdown (SIGTERM / 15 - default)
kill 2450

# 2. Reload Nginx configuration without dropping connections (SIGHUP / 1)
sudo kill -HUP 950

# 3. Force kill ONLY if SIGTERM fails after waiting (SIGKILL / 9)
sudo kill -9 2450

# 4. Stop all processes named exactly "stress-ng" gracefully
sudo killall stress-ng
```

**Expected output:**
- On success, `kill` and `killall` print **nothing** and return exit code `0`.
- If the PID doesn't exist or you lack permission:
```text
bash: kill: (950) - Operation not permitted
```
or
```text
killall: stress-ng: no process found
```

> [!WARNING]
> On Linux, `killall <name>` targets processes by name. Never run `killall` with a broad name without checking `pgrep -a <name>` or `ps aux | grep <name>` first—and note that on legacy Unix systems (like Solaris), `killall` with no caution kills *all* processes!

---

### 5. `nice` and `renice` — Controlling CPU Priority
- `nice`: Launch a **new** command with a specific niceness (`-20` to `+19`).
- `renice`: Change the niceness of an **already running** PID, PGID, or user's processes.
- **Permissions:** Normal user can launch with or raise niceness (`0` to `+19`) on their own processes. **Setting negative nice values (`-1` to `-20`) or lowering niceness back toward `0` requires `sudo`**.
- **Distro compatibility:** Identical on Ubuntu/Debian and RHEL/Rocky Linux.

```bash
# Start a heavy tar backup at low CPU priority (+15) as a normal user
nice -n 15 tar -czf /tmp/logs-backup.tar.gz /var/log/nginx

# Lower priority of an already running PID (2450) to +10
renice -n 10 -p 2450

# Boost priority of a critical process to -5 (requires sudo)
sudo renice -n -5 -p 1420
```

**Expected output (for `renice`):**
```text
2450 (process ID) old priority 0, new priority 10
```

---

### 6. Foreground, Background (`&`), `jobs`, `fg`, `bg`, and `nohup`
Used to manage long-running tasks from an interactive shell.
- **Permissions:** Normal user (unless the command itself needs `sudo`).
- **Distro compatibility:** Built-in shell features (`jobs`, `fg`, `bg`) and GNU coreutils (`nohup`) behave identically on Ubuntu/Debian and RHEL/Rocky Linux.

```bash
# Start a task in the background (&)
sleep 300 &

# View background/stopped jobs in your current shell
jobs -l
```

**Expected output:**
```text
[1] 2610
[1]+  2610 Running                 sleep 300 &
```

**Managing paused or disconnected jobs:**
```bash
# Pause a running foreground job with Ctrl+Z, then resume it in background:
bg %1

# Bring job #1 back to the foreground:
fg %1

# Run a long migration script so it SURVIVES SSH disconnect:
nohup python3 migrate_db.py > migrate.log 2>&1 &
```

**Expected output (`nohup`):**
```text
[2] 2694
```
*(Because stdout and stderr are redirected to `migrate.log`, the script keeps running safely even if your SSH connection drops, and all output is saved in `migrate.log`.)*

---

## Real-World DevOps Use Cases

### Scenario 1: Stopping a Runaway Script on an AWS EC2 Production Server
An EC2 instance hosting a web API triggers a CloudWatch **CPUUtilization > 95%** alarm. Users report timeouts.

1. SSH into the EC2 instance and run `top` (or `htop`).
2. You spot `python3 generate_report.py` (PID `4812`) consuming `198%` CPU (nearly 2 full vCPUs) and growing RAM usage.
3. Instead of panicking with `kill -9`, you check its nice value and send a polite signal first, or lower its priority if it must finish:
   ```bash
   # Option A: Throttle it so the web API stays responsive
   sudo renice -n 19 -p 4812

   # Option B: Stop it gracefully first
   sudo kill -15 4812
   # Verify after 5-10 seconds with ps -p 4812; only use -9 if truly hung
   ```
4. The API latency drops back to normal immediately without corrupting database transactions.

### Scenario 2: Graceful Zero-Downtime Reloads & Safe Long Migrations
During a CI/CD deployment or database maintenance on Ubuntu/Rocky Linux servers:
- **Reloading Nginx after SSL/config updates:** DevOps automation sends `SIGHUP` (`systemctl reload nginx` or `kill -HUP <master_pid>`). The master process spins up new workers with the new config while old workers finish serving in-flight HTTP requests before exiting.
- **Running a 45-minute S3 sync over SSH:** Running `aws s3 sync /data s3://my-bucket/` in the foreground risks aborting halfway if your home Wi-Fi drops. Wrapping it with `nohup aws s3 sync /data s3://my-bucket/ > s3-sync.log 2>&1 &` guarantees it completes on the EC2 instance regardless of your laptop's connection.

---

## Troubleshooting

### 1. A Zombie (`Z`) Process Won't Die After `kill -9`
- **Why it happens:** The child process already terminated, but its parent process has a bug and never called `wait()` to read its exit code.
- **How to investigate & fix safely:**
  ```bash
  # Find zombie processes and their Parent PID (PPID)
  ps -eo pid,ppid,stat,cmd | grep 'Z'
  ```
  Example output: `5102  5080 Z+   [worker] <defunct>`
  - Do **not** run `kill -9 5102` (it does nothing).
  - First notify the parent (`sudo kill -SIGCHLD 5080`) or gracefully restart the parent service (`sudo systemctl restart my-app` or `kill 5080`). Once the parent exits or reaps it, the zombie disappears.

### 2. Process Stuck in `D` (Uninterruptible Sleep) State
- **Why it happens:** The process is blocked inside a kernel I/O call—commonly an unreachable **AWS EFS / NFS mount** or a failing EBS disk. Even `kill -9` cannot terminate a `D`-state process immediately.
- **How to investigate & fix safely:**
  - Check `dmesg -T | tail -n 30` for disk or NFS timeout errors.
  - Check mounts (`mount | grep nfs` or `df -h`—note `df` may hang on dead NFS mounts).
  - Fix the underlying storage/network issue (e.g., security group blocking NFS port 2049, or lazy unmount with `sudo umount -l /mnt/efs` if safe). Once the kernel I/O unblocks, the process wakes up and processes pending signals.

### 3. `kill: Operation not permitted`
- **Why it happens:** You are logged in as a regular user (`ubuntu`, `ec2-user`) and trying to signal a process owned by `root` or another service account (`postgres`, `nginx`).
- **Fix:** Verify the owner with `ps -fp <PID>` and prefix with `sudo` only after confirming it is safe to stop that process.

### 4. High CPU Steal (`%st`) in `top` on AWS EC2
- **Why it happens:** On burstable EC2 instances (`t2`, `t3`, `t4g`), when CPU credits drop to zero, the AWS hypervisor throttles your instance's CPU, showing high `%st` in `top`.
- **Fix:** Check `CPUCreditBalance` in AWS CloudWatch; optimize the noisy process (`renice` / fix tight loops), enable Unlimited mode, or move to a non-burstable instance family (`m6i` / `c6i`).

---

## Best Practices

1. **Always try `SIGTERM` (`kill <PID>`) before `SIGKILL` (`kill -9 <PID>`):** `SIGKILL` leaves lock files, half-written files, and open database transactions behind.
2. **Never kill a PID blindly:** Always run `ps -fp <PID>` first to confirm the exact command, user, and parent before sending any signal.
3. **Use `systemd` for production services, not `nohup`:** `nohup` is great for one-off maintenance scripts, but production apps belong in `systemd` unit files (or containers) so they auto-restart on crash and reboot, and log cleanly to `journald`.
4. **Use `nice`/`renice` proactively for batch jobs:** Put backups, log compression (`gzip`), and virus scans at `nice -n 15` or `19` in cron jobs so they never starve live web traffic.
5. **Avoid `killall` in automated scripts unless necessary:** Process names can match unintended helper scripts. Prefer PID files, `systemctl`, or `pgrep -f` verification first.
6. **Follow least privilege:** Never run application processes as `root` just to avoid permission issues; run them under dedicated service users (`www-data`, `appuser`) so a compromised or buggy process cannot harm the OS.

---

## Interview Preparation

**Q1. What is the difference between `kill <PID>` (`SIGTERM`) and `kill -9 <PID>` (`SIGKILL`)?**
- **Answer:** `kill <PID>` sends `SIGTERM` (signal 15), which politely asks the process to terminate. The application can catch `SIGTERM`, finish active requests, close database connections, and clean up temporary files. `kill -9` sends `SIGKILL` (signal 9), which goes straight to the kernel to terminate the process immediately; it cannot be caught or ignored, risking data corruption or stale lock files.

**Q2. What is a zombie process, does it consume RAM, and how do you remove it?**
- **Answer:** A zombie (`Z` state) is a child process that has finished executing, but its parent has not yet read its exit status (`wait()`). It consumes zero CPU and zero RAM—only a PID slot in the kernel process table. You cannot `kill -9` a zombie because it is already dead; instead, you notify, restart, or terminate its **parent process** (found via `PPID`), allowing `systemd` (PID 1) to adopt and reap it.

**Q3. Explain the difference between an orphan process and a zombie process.**
- **Answer:** An **orphan** is a *still-running* child whose parent exited first; Linux automatically re-parents it to PID 1 (`systemd`). A **zombie** is an *already-dead* child whose parent is still alive but hasn't collected its exit status.

**Q4. (Scenario) You launch a database backup script over SSH using `./backup.sh &`, and 5 minutes later your laptop disconnects. When you reconnect, the backup stopped. Why, and how do you prevent it?**
- **Answer:** Adding `&` puts the job in the shell's background, but it remains attached to the terminal session. When SSH disconnected, the terminal sent `SIGHUP` (hangup) to the shell and its background jobs, terminating `backup.sh`. To prevent this, run it with `nohup ./backup.sh > backup.log 2>&1 &` (or inside `tmux`/`screen`, or as a `systemd` service).

**Q5. (Scenario) An EC2 server is sluggish, and `top` shows load average `8.5` on a 2-vCPU instance, yet `%Cpu(s)` shows `5% us` and `65% wa`. What is happening, and how do you investigate?**
- **Answer:** High load average with low user CPU (`5% us`) and high I/O wait (`65% wa`) means processes are stuck waiting on slow disk or network storage (many likely in `D` state), not heavy CPU math. I would check `ps -eo pid,stat,comm | grep ' D'` to identify blocked processes, inspect disk/EBS latency (`iostat` / CloudWatch EBS metrics), or check for hung NFS/EFS mounts.

---

## Quick Revision

### Key Takeaways
- A **process** is a running instance of a program with a unique **PID** and **PPID**, rooted at **PID 1 (`systemd`)**.
- Always inspect with `ps` / `top` / `htop` before acting, and always try **`SIGTERM` (`kill`)** before **`SIGKILL` (`kill -9`)**.
- **Nice values** range from **`-20` (highest priority, `sudo` required)** to **`+19` (lowest priority)**.
- **Zombies (`Z`)** are already dead—fix or restart their **parent (`PPID`)**.
- Use **`nohup ... > file.log 2>&1 &`** (or `tmux`) for one-off commands that must survive SSH drops, and **`systemd`** for permanent production services.

### Command Cheat Sheet

| Command | Purpose | Needs `sudo`? | Distro Notes |
| :--- | :--- | :--- | :--- |
| `ps aux` / `ps -ef` | Snapshot of all running processes (`-ef` shows `PPID`) | No | Built-in on Ubuntu/Debian & RHEL/Rocky |
| `top` | Live CPU, RAM, load average, and process viewer | No (Yes to kill others) | Built-in on Ubuntu/Debian & RHEL/Rocky |
| `htop` | Interactive color process monitor with tree/search | No (Yes to kill others) | `apt install htop` (Ubuntu); `dnf install epel-release && dnf install htop` (RHEL/Rocky) |
| `kill <PID>` | Send `SIGTERM` (15) for graceful shutdown | Only for others' PIDs | Built-in everywhere |
| `kill -9 <PID>` | Send `SIGKILL` (9) force-stop (last resort) | Only for others' PIDs | Built-in everywhere |
| `killall <name>` | Signal all processes matching exact name | Only for others' PIDs | `psmisc` pkg: `apt install psmisc` / `dnf install psmisc` |
| `nice -n 10 <cmd>` | Start command with lower CPU priority (`+10`) | Only for negative values | Built-in everywhere |
| `renice -n 10 -p <PID>` | Change priority of a running PID | Only for negative / others' PIDs | Built-in everywhere |
| `jobs` / `fg` / `bg` | List and switch background/paused shell jobs | No | Shell built-ins |
| `nohup <cmd> > out.log 2>&1 &` | Run background command immune to SSH logout | Only if `<cmd>` needs it | Built-in everywhere |
