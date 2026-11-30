# Process Management
> Monitoring, prioritizing, backgrounding, and terminating running programs on an AWS EC2 Linux instance.

---

## 1. Introduction
- A **program** is a file stored on disk (like `/usr/bin/python3`); a **process** is a running instance of that program in memory.
- Every process gets a unique **PID** (Process ID) and is launched by a parent process (**PPID**).
- Linux manages thousands of background services (**daemons**) and foreground commands simultaneously using CPU scheduling.
- **Analogy:** A recipe book on a shelf is a *program*; a chef actively cooking from it in the kitchen is a *process*, and the kitchen manager deciding who gets stove time is the *Linux kernel*.

## 2. Why Is It Needed?
- **Resource control:** Identify runaway processes eating 100% CPU or RAM before an EC2 instance freezes or hits OOM (Out of Memory).
- **Zero-downtime recovery:** Gracefully stop or reload stuck services (like Nginx or a Java/Node app) instead of rebooting the server.
- **Long-running tasks:** Keep deployments, backups, or log transfers running even if your SSH session disconnects.
- **Cost & stability:** Right-size EC2 instances by checking actual process resource usage instead of guessing.

## 3. How It Works
1. You run a command or start a service; the kernel assigns it a **PID** and tracks its owner, memory, and CPU state.
2. Process `PID 1` (`systemd` on modern Linux) sits at the top of the process tree and adopts orphaned processes.
3. The kernel scheduler slices CPU time across processes based on **priority / niceness** (`-20` highest priority to `+19` lowest, default `0`).
4. Processes transition between states: **Running (`R`)**, **Sleeping (`S`)**, **Stopped (`T`)**, or **Zombie (`Z`)**.
5. To control a process, you send it a **signal** (e.g., `SIGTERM` to stop cleanly, `SIGKILL` to force-stop, `SIGSTOP` to pause).

```text
  PID 1 (systemd)
   ├── sshd (PPID: 1)
   │    └── bash (PPID: <sshd-pid>)
   │         └── sleep 300 &   <-- Background job in current shell
   └── nginx (PPID: 1)         <-- System daemon
```

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `ps` | Shows a static snapshot of running processes | No |
| `top` | Displays real-time CPU, memory, and process usage | No |
| `htop` | Interactive, color-coded real-time process viewer | No (to view) |
| `kill` | Sends a signal (default `SIGTERM`) to a process by PID | Only for others' processes |
| `killall` | Sends a signal to all processes matching a command name | Only for others' processes |
| `nice` | Starts a new command with a custom CPU priority (`-20` to `19`) | Only for negative values |
| `nohup` | Runs a command immune to SSH hangup (`SIGHUP`) | No |
| `jobs` | Lists background and stopped jobs in the current shell | No |
| `bg` | Resumes a stopped job in the background | No |
| `fg` | Brings a background or stopped job to the foreground | No |

> **OS Difference (Amazon Linux 2023 vs Ubuntu):**
> - `ps`, `top`, `kill`, `nice`, `nohup`, `jobs`, `bg`, `fg` are built-in / pre-installed on both.
> - `htop` is usually not pre-installed: run `sudo dnf install -y htop` (AL2023) or `sudo apt update && sudo apt install -y htop` (Ubuntu).
> - `killall` comes from the `psmisc` package: pre-installed on most Ubuntu AMIs, or install with `sudo dnf install -y psmisc` (AL2023) / `sudo apt install -y psmisc` (Ubuntu).

### Viewing Processes (`ps`, `top`, `htop`)

```bash
# Show all running processes with user, PID, CPU%, MEM%, and command
ps aux
```
Expected output:
```text
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  1.2 168936 12340 ?        Ss   08:00   0:02 /usr/lib/systemd/systemd
ec2-user    1420  0.0  0.5  22140  5120 pts/0    Ss   08:15   0:00 -bash
ec2-user    1485  0.0  0.3  44280  3400 pts/0    R+   08:16   0:00 ps aux
```

```bash
# Filter for a specific process without showing grep itself
ps -ef | grep [n]ginx
```
Expected output:
```text
root        1512       1  0 08:17 ?        00:00:00 nginx: master process /usr/sbin/nginx
nginx       1513    1512  0 08:17 ?        00:00:00 nginx: worker process
```

```bash
# Live interactive process monitor (press q to quit, M to sort by memory, P by CPU)
top
```
Expected output:
```text
top - 08:18:10 up 18 min,  1 user,  load average: 0.02, 0.04, 0.01
Tasks:  98 total,   1 running,  97 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.3 us,  0.3 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :    948.2 total,    412.5 free,    230.4 used,    305.3 buff/cache

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
      1 root      20   0  168936  12340   8420 S   0.0   1.3   0:02.14 systemd
   1420 ec2-user  20   0   22140   5120   3380 S   0.0   0.5   0:00.05 bash
```

```bash
# Interactive visual monitor with tree view (F5), search (F3), and kill (F9)
htop
```
Expected output:
```text
  CPU[|                                                    0.7%]   Tasks: 32, 41 thr; 1 running
  Mem[||||||||||||||||||||||||||||||||||||||||||||||  230M/948M]   Load average: 0.02 0.04 0.01
  Swp[                                                    0K/0K]   Uptime: 00:18:45

    PID USER      PRI  NI  VIRT   RES   SHR S CPU% MEM%   TIME+  Command
   1420 ec2-user   20   0 22140  5120  3380 S  0.0  0.5  0:00.05 -bash
```

- **Key `ps` flags:** `a` (all users), `u` (user/CPU/MEM columns), `x` (include background daemons with no terminal), `-ef` (full format showing `PPID`).

### Stopping & Prioritizing (`kill`, `killall`, `nice`)

```bash
# Gracefully stop a process by PID (sends SIGTERM / 15)
kill <PID>

# Force-kill an unresponsive process (sends SIGKILL / 9 — cannot be ignored)
kill -9 <PID>

# Stop all processes matching an exact name
killall sleep

# Start a CPU-heavy script with lower priority (higher niceness = nicer to other apps)
nice -n 10 tar -czf logs.tar.gz /var/log/app/
```

| Signal | Number | Behavior |
|--------|--------|----------|
| `SIGHUP` | `1` | Hangup / often tells daemons (like Nginx) to reload config |
| `SIGTERM` | `15` | Default; asks the process to clean up and exit gracefully |
| `SIGKILL` | `9` | Immediate OS-level termination; risk of data corruption |

### Backgrounding & Disconnecting (`nohup`, `jobs`, `bg`, `fg`)

```bash
# Run a command immune to SSH logout; output goes to nohup.out
nohup python3 app.py > app.log 2>&1 &

# List jobs started in the current shell
jobs
```
Expected output:
```text
[1]+  Running                 nohup python3 app.py > app.log 2>&1 &
```

```bash
# Pause a foreground process with Ctrl+Z, then resume it in background or foreground
bg %1
fg %1
```

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Install `htop` and Inspect System Load
1. Install `htop` and `killall` support (`psmisc`) for your OS:
   ```bash
   # On Amazon Linux 2023:
   sudo dnf install -y htop psmisc

   # On Ubuntu:
   sudo apt update && sudo apt install -y htop psmisc
   ```
2. Launch `htop`, press `F5` to toggle tree view (`PID 1` at the root), then press `q` to quit.
   - **What this teaches:** How `systemd` spawns and parents every service and SSH session on EC2.

### Exercise 2: Foreground, Pause (`Ctrl+Z`), `jobs`, `bg`, and `fg`
1. Start a dummy process in the foreground:
   ```bash
   sleep 300
   ```
2. Press `Ctrl+Z` to pause it, then inspect shell jobs:
   ```bash
   jobs
   ```
   Expected output:
   ```text
   [1]+  Stopped                 sleep 300
   ```
3. Resume it in the background, verify with `ps`, then bring it back to foreground and stop it with `Ctrl+C`:
   ```bash
   bg %1
   ps -ef | grep [s]leep
   fg %1
   ```
   - **What this teaches:** Moving tasks between foreground and background without opening another SSH window.

### Exercise 3: Keep a Task Alive After SSH Disconnect (`nohup`)
1. Run a background loop using `nohup`:
   ```bash
   nohup bash -c 'for i in {1..60}; do date >> ~/heartbeat.log; sleep 5; done' >/dev/null 2>&1 &
   ```
2. Disconnect from EC2 (`exit`), reconnect from PowerShell, and check that it is still running:
   ```bash
   ps aux | grep [h]eartbeat.log
   tail -n 3 ~/heartbeat.log
   ```
   Expected output:
   ```text
   ec2-user  <PID>  0.0  0.2  ...  bash -c for i in {1..60}; do date >> ~/heartbeat.log; sleep 5; done
   ```
   - **What this teaches:** Why `nohup` + `&` prevents long scripts from dying when your SSH connection drops.

### Exercise 4: Lower Priority with `nice` and Terminate with `kill` / `killall`
1. Start two `sleep` processes—one with lower priority (`nice -n 15`):
   ```bash
   nice -n 15 sleep 400 &
   sleep 400 &
   ps -o pid,ni,cmd -C sleep
   ```
   Expected output:
   ```text
       PID  NI CMD
     <PID1>  15 sleep 400
     <PID2>   0 sleep 400
   ```
2. Gracefully terminate one by PID and the rest by name:
   ```bash
   kill <PID1>
   killall sleep
   ```
   - **What this teaches:** Inspecting niceness (`NI`) and safely terminating processes by PID or name.

### Cleanup
```bash
# Stop any remaining test processes and delete the test log
killall sleep 2>/dev/null
pkill -f heartbeat.log 2>/dev/null
rm -f ~/heartbeat.log ~/nohup.out
```
- **AWS Note:** If you created a test EC2 instance only for practice, terminate or stop it in the AWS Console to avoid charges.

## 6. Real-World DevOps Usage
- **Nginx & web servers:** Use `ps aux | grep nginx` to verify master/worker processes are alive and `kill -HUP <master-pid>` (or `systemctl reload nginx`) to reload config with zero dropped connections.
- **CI/CD & Jenkins agents:** Run build agents or deployment scripts with `nice -n 10` so heavy builds (`docker build`, `mvn package`) do not starve live application traffic on shared hosts.
- **Docker containers:** Containers are isolated Linux processes—`ps aux` on the EC2 host actually shows processes running inside containers (`containerd-shim`, `node`, `java`).
- **Incident triage:** When an EC2 instance alarms on high CPU in CloudWatch, SSH in and run `top` or `htop` immediately to pinpoint the exact PID consuming CPU/RAM.

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `kill: (1234) - Operation not permitted` | Process is owned by `root` or another user | Run with `sudo kill <PID>` |
| `kill: (1234) - No such process` | Process already exited or PID was mistyped | Re-check live PIDs with `ps aux \| grep <name>` |
| `bash: htop: command not found` | `htop` is not installed on minimal EC2 images | Install with `sudo dnf install -y htop` (AL2023) or `sudo apt install -y htop` (Ubuntu) |
| Process ignores `kill <PID>` | App caught `SIGTERM` or is hung on I/O | Wait a few seconds, then use `sudo kill -9 <PID>` |
| Background job dies when SSH closes | Started with `&` only, without `nohup` | Use `nohup <cmd> > out.log 2>&1 &` or a `systemd` service |

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `kill <PID>` and `kill -9 <PID>`?
   A: `kill <PID>` sends `SIGTERM` (15), allowing the process to clean up and exit gracefully. `kill -9 <PID>` sends `SIGKILL` (9), forcing immediate termination by the kernel without cleanup.

2. Q: How do you find the PID of a running application like `nginx` or `python3`?
   A: Run `ps aux | grep [n]ginx` or `pgrep -a nginx` to list matching processes and their PIDs.

3. Q: What happens to a process started with `command &` if your SSH session disconnects?
   A: It receives `SIGHUP` from the closing terminal and usually terminates unless started with `nohup`, `disown`, `tmux`/`screen`, or `systemd`.

**Intermediate:**
4. Q: An EC2 instance hits 100% CPU and responds slowly. How do you identify and mitigate the culprit without rebooting?
   A: Run `top` (or `htop`) to find the top CPU-consuming PID, verify what it is with `ps -fp <PID>`, check its logs, and either lower its priority with `renice` or gracefully stop/restart it with `kill <PID>` (or `systemctl restart <service>`).

5. Q: What is a zombie (`Z`) process, and why doesn't `kill -9` remove it?
   A: A zombie is a finished process whose exit status hasn't been read by its parent (`PPID`). Because it is already dead, `kill -9` has no effect—you must signal or restart its parent process so it reaps the child.

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `ps aux` | Static snapshot of all running processes across all users |
| `top` / `htop` | Live CPU, memory, and load monitoring (`q` to quit) |
| `SIGTERM` vs `SIGKILL` | `kill <PID>` asks cleanly (`15`); `kill -9 <PID>` force-kills (`9`) |
| `nice` | Adjusts CPU scheduling priority (`-20` highest to `+19` lowest) |
| `nohup ... &` | Keeps a background command running after SSH logout |
| `jobs` / `bg` / `fg` | Manage stopped (`Ctrl+Z`) and background jobs in your current shell |

**Must-remember commands:**
```bash
ps aux | grep [a]pp        # Find a running process and its PID
top                        # Live CPU and memory monitor
kill -9 <PID>              # Force-terminate a stuck process
nohup ./script.sh &        # Run safely across SSH disconnects
jobs && fg %1              # View shell jobs and bring job 1 to foreground
```

---
*Topic 07 of 20 | Linux Fundamentals for DevOps*
