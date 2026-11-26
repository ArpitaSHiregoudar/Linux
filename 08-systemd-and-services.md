# Systemd and Service Management: The Control Tower of Linux

How Linux boots up, keeps background applications running reliably, and records everything they do.

---

## What is it?

When you log into a Linux server, dozens of programs are already running silently in the background—handling SSH logins, serving web pages, syncing the system clock, and managing networks. These background programs are called **services** (or **daemons**). **Systemd** is the system and service manager that starts, monitors, restarts, and stops them.

### Real-World Analogy: The Building Facilities Manager

Imagine a large modern office building opening every morning:

- Someone has to unlock the doors, turn on the main power **before** starting the elevators, start the HVAC system, and keep checking all day that nothing tripped or broke.
- If a water pump shuts off unexpectedly, the facilities manager immediately restarts it and writes down what happened in a central logbook.
- When the building closes at night, the manager shuts everything down in the reverse, safe order.

On a Linux machine, **systemd** is that building facilities manager.

### Key Technical Terms

| Term | Plain-English Meaning |
| :--- | :--- |
| **Init System** | The very first user-space program started by the Linux kernel at boot. It always gets **PID 1** (Process ID 1) and acts as the parent of all other processes. |
| **Daemon / Service** | A background program (like `nginx`, `sshd`, or `dockerd`) that runs continuously without an interactive terminal window. |
| **systemd** | The modern Linux init system and service manager used by Ubuntu, Debian, RHEL, Rocky Linux, and Amazon Linux. |
| **Unit & Unit File** | Any resource systemd manages (a service, mount point, timer, or boot target). Its configuration lives in a plain-text **unit file** (such as `nginx.service`). |
| **`systemctl`** | The primary command-line tool you use to talk to systemd—start, stop, enable, inspect, and manage services. |
| **`journald` / `journalctl`** | `systemd-journald` is the centralized logging daemon; `journalctl` is the command used to read and filter those logs. |
| **Target** | A named group of units that defines a system state (for example, "multi-user server with networking" or "graphical desktop"). |

---

## Why is it needed?

Before systemd became standard around 2015, Linux distributions used older init systems like **SysVinit** (System V Init). SysVinit relied on collections of shell scripts and had serious limitations for modern servers and cloud environments:

1. **Slow, Sequential Boots:** SysVinit ran startup scripts one after another in order. If one script stalled, the whole boot waited. Systemd starts independent services **in parallel**, making server boots and EC2 instance launches dramatically faster.
2. **No Built-In Auto-Healing:** If a web server crashed under SysVinit, it stayed dead until an admin noticed or a separate monitoring script restarted it. Systemd watches processes and can **automatically restart** crashed services in seconds.
3. **Lost Child Processes:** Traditional init systems tracked processes using `.pid` files, which broke easily when apps spawned worker processes. Systemd puts every service inside a Linux **cgroup** (control group), tracking the main process and every child process reliably.
4. **Fragmented Logs:** Different apps wrote logs to different files with different formats. Systemd captures standard output, error streams, and system events in one unified journal (`journalctl`).
5. **Cross-Distro Consistency:** Before systemd, writing startup scripts meant maintaining separate bash scripts for Ubuntu and RHEL. A single systemd unit file works almost identically across all modern Linux distributions.

For **Linux administrators and DevOps engineers**, systemd is the standard way to run production workloads (Nginx, PostgreSQL, `kubelet`, `containerd`, monitoring agents, and custom backend APIs) on virtual machines and cloud instances.

---

## How does it work?

Here is what happens from the moment a Linux server powers on to when you manage a running service:

1. **Kernel Starts PID 1:** After the Linux kernel loads hardware drivers and mounts the root filesystem, it launches `/sbin/init` (a symbolic link to `/lib/systemd/systemd`) as **PID 1**.
2. **Default Target Lookup:** Systemd checks `default.target` (typically pointing to `multi-user.target` on servers or `graphical.target` on desktops) to know which services must be running.
3. **Dependency Resolution & Parallel Start:** Systemd reads unit files and builds a dependency graph using directives like `After=`, `Requires=`, and `Wants=`. Independent services launch in parallel instead of waiting in a single-file line.
4. **Cgroup Isolation:** Each service starts inside its own dedicated Linux **cgroup**. Systemd knows exactly which processes belong to which service, how much memory/CPU they use, and how to cleanly stop all of them together.
5. **Centralized Logging:** Any output written by a service to `stdout` or `stderr` is automatically captured by `systemd-journald`, tagged with timestamps, PID, and unit name.
6. **Runtime Control:** Once the system is up, administrators and automation tools use `systemctl` to start, stop, reload, or inspect services, and `journalctl` to read logs.

```mermaid
flowchart TD
    Kernel["Linux Kernel Boots"] --> PID1["Starts systemd (PID 1)"]
    PID1 --> Target["Reads default.target (e.g., multi-user.target)"]
    Target --> Graph["Resolves Dependencies & Starts Units in Parallel"]
    Graph --> SvcA["Service A (sshd.service) in Cgroup"]
    Graph --> SvcB["Service B (nginx.service) in Cgroup"]
    Graph --> SvcC["Service C (myapp.service) in Cgroup"]
    SvcA & SvcB & SvcC --> Journal["systemd-journald (Central Logs)"]
    Admin["Admin / DevOps Engineer"] -->|systemctl| PID1
    Admin -->|journalctl| Journal
```

---

## Important Concepts

### 1. `systemd` vs. Legacy `init` (SysVinit)

| Feature | Legacy SysVinit | Modern `systemd` |
| :--- | :--- | :--- |
| **Boot Execution** | Sequential (one script at a time) | Parallel (dependency & socket-based) |
| **Configuration** | Imperative Bash scripts (`/etc/init.d/`) | Declarative INI-style unit files |
| **Process Tracking** | `.pid` files (easy to lose track) | Linux `cgroups` (tracks all child processes) |
| **Auto-Restart on Crash** | Not built-in | Built-in (`Restart=on-failure` / `always`) |
| **Logging** | Scattered text files in `/var/log/` | Centralized binary journal (`journalctl`) |
| **System States** | Numbered Runlevels (`0` to `6`) | Named Targets (`multi-user.target`, etc.) |

---

### 2. Unit Types and Where Unit Files Live

A **unit** is anything systemd manages. Common unit types include:

- **`.service`**: Background daemons and applications (most common).
- **`.target`**: Groups of units representing a boot state.
- **`.timer`**: Scheduled jobs (modern alternative to `cron`).
- **`.socket`**: Network or IPC sockets that start a service on demand.
- **`.mount`**: Filesystem mount points.

Unit files exist in three locations, listed from **lowest** to **highest** priority:

| Directory | Purpose | Should You Edit It? |
| :--- | :--- | :--- |
| `/lib/systemd/system/` *(Ubuntu/Debian)*<br>`/usr/lib/systemd/system/` *(RHEL/Rocky)* | Default unit files installed by `apt` or `dnf` packages | **No** — package updates overwrite your changes |
| `/run/systemd/system/` | Runtime, temporary unit files (lost on reboot) | **No** — managed dynamically |
| `/etc/systemd/system/` | Custom unit files and admin overrides | **Yes** — highest priority, safe across updates |

---

### 3. Anatomy of a Service Unit File

Here is a clean, production-style custom unit file at `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Python Web API Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp/myapp.env
ExecStart=/opt/myapp/venv/bin/python /opt/myapp/app.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

- **`[Unit]`**: Metadata and ordering. `After=network-online.target` ensures networking is ready before the app starts.
- **`[Service]`**: How to run the process.
  - `User=` / `Group=`: Runs as a non-root user for security.
  - `WorkingDirectory=`: Folder the app runs inside.
  - `EnvironmentFile=`: Loads environment variables (like database URLs) safely from a root-protected file.
  - `ExecStart=`: Full, absolute path to the command to run.
  - `Restart=on-failure` & `RestartSec=5`: Waits 5 seconds and restarts the app if it crashes with a non-zero exit code.
- **`[Install]`**: Controls what happens when you run `systemctl enable`. `WantedBy=multi-user.target` means it starts during normal server boot.

---

### 4. Targets vs. Runlevels

Older Linux systems used numbered **runlevels** (`0`–`6`). Systemd replaces them with descriptive **targets**:

| Legacy Runlevel | Systemd Target | Meaning |
| :--- | :--- | :--- |
| `0` | `poweroff.target` | Shut down and power off the machine |
| `1` | `rescue.target` | Single-user rescue mode (minimal shell for repairs) |
| `3` | `multi-user.target` | Full multi-user mode with networking, **no GUI** (standard for servers) |
| `5` | `graphical.target` | Multi-user mode **with GUI** (desktops/workstations) |
| `6` | `reboot.target` | Shut down and reboot |

---

### 5. `start`/`stop` vs. `enable`/`disable` (Critical Distinction)

Beginners often confuse starting a service with enabling it. They control two completely different timelines:

| Action | Affects Now (Runtime)? | Affects Next Boot? |
| :--- | :--- | :--- |
| `systemctl start` | Yes (starts now) | No |
| `systemctl stop` | Yes (stops now) | No |
| `systemctl enable` | **No** (stays stopped if not running!) | Yes (creates symlink to start at boot) |
| `systemctl disable` | **No** (keeps running until stopped/rebooted) | Yes (removes boot symlink) |
| `systemctl enable --now` | Yes (starts now) | Yes (starts at boot) |
| `systemctl mask` | No | Blocks manual **and** boot startup (links unit to `/dev/null`) |

---

## Practical Linux Commands

> **Permissions Note:**
> - **Read-only status checks** (`systemctl status`, `is-active`, `is-enabled`, `list-units`) work as a **normal user**.
> - **State-changing actions** (`start`, `stop`, `restart`, `reload`, `enable`, `disable`, `daemon-reload`) require **`sudo` / root**.
> - **`journalctl`**: On Ubuntu/Debian, users in the `adm` or `systemd-journal` group can view logs without `sudo`. On RHEL/Rocky Linux (and for full system logs on any distro), use `sudo journalctl`.

> **Distro Naming Differences:**
> Systemd commands are identical across Ubuntu/Debian and RHEL/Rocky Linux, **but package service names sometimes differ**:
> - **SSH server:** `ssh` (Ubuntu/Debian) vs. `sshd` (RHEL/Rocky Linux)
> - **Apache web server:** `apache2` (Ubuntu/Debian) vs. `httpd` (RHEL/Rocky Linux)
> - **Nginx / Docker:** `nginx` and `docker` on both.

---

### 1. Checking Service Status

**Permission:** Normal user (use `sudo` if recent log lines are hidden).

```bash
systemctl status nginx
```

**Expected Output:**

```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2026-11-26 10:15:22 UTC; 3h 12min ago
       Docs: man:nginx(8)
   Main PID: 1420 (nginx)
      Tasks: 3 (limit: 2293)
     Memory: 14.2M
        CPU: 1.420s
     CGroup: /system.slice/nginx.service
             ├─1420 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             ├─1421 "nginx: worker process"
             └─1422 "nginx: worker process"

Nov 26 10:15:22 web-01 systemd[1]: Starting A high performance web server and a reverse proxy server...
Nov 26 10:15:22 web-01 systemd[1]: Started A high performance web server and a reverse proxy server.
```

**What this means:**
- **`Loaded:`** Shows the unit file path (`/lib/systemd/system/...` on Ubuntu/Debian; `/usr/lib/systemd/system/...` on RHEL/Rocky) and whether it is **`enabled`** at boot.
- **`Active:`** Shows **`active (running)`**, meaning the service is healthy and running, plus its uptime. Other common states: `inactive (dead)` or `failed`.
- **`Main PID:`** The primary process ID (`1420`).
- **`CGroup:`** Shows the master process and its two worker processes tracked together by systemd.
- **Bottom lines:** The most recent log entries from `journald` for this service.

Quick boolean checks (useful in scripts and CI/CD pipelines):

```bash
systemctl is-active nginx     # Outputs: active (exit code 0) or inactive (non-zero)
systemctl is-enabled nginx    # Outputs: enabled or disabled
```

---

### 2. Starting, Stopping, Restarting, and Reloading Services

**Permission:** Requires `sudo` / root.

```bash
# Start a stopped service immediately (does NOT enable at boot)
sudo systemctl start nginx

# Stop a running service cleanly
sudo systemctl stop nginx

# Full stop + start (drops active connections briefly)
sudo systemctl restart nginx

# Graceful config reload (keeps active connections alive, if supported by the app)
sudo systemctl reload nginx

# Reload if supported, otherwise restart
sudo systemctl reload-or-restart nginx
```

- **Distro examples for SSH & Apache:**
  - Ubuntu/Debian: `sudo systemctl restart ssh` and `sudo systemctl restart apache2`
  - RHEL/Rocky Linux: `sudo systemctl restart sshd` and `sudo systemctl restart httpd`

*(Most `systemctl` state-change commands return no output on success and exit with code `0`.)*

---

### 3. Enabling and Disabling Services at Boot

**Permission:** Requires `sudo` / root.

```bash
# Enable at boot AND start immediately (most common after installing a service)
sudo systemctl enable --now nginx
```

**Expected Output:**

```text
Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /lib/systemd/system/nginx.service.
```

*(On RHEL/Rocky Linux, the target path on the right side will be `/usr/lib/systemd/system/nginx.service`.)*

```bash
# Disable at boot (does NOT stop the currently running service)
sudo systemctl disable nginx

# Disable at boot AND stop immediately
sudo systemctl disable --now nginx
```

---

### 4. Listing Services and Finding Failures

**Permission:** Normal user.

```bash
# List all currently running services
systemctl list-units --type=service --state=running

# Show only failed units across the entire system
systemctl --failed
```

**Expected Output (`systemctl --failed`):**

```text
  UNIT          LOAD   ACTIVE SUB    DESCRIPTION
● myapp.service loaded failed failed My Python Web API Service

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.
1 loaded units listed.
```

---

### 5. Reloading Unit Files & Safely Customizing Services

**Permission:** Requires `sudo` / root.

Whenever you create or edit a `.service` file, systemd does **not** automatically notice the file change on disk. Tell systemd to re-read unit files first:

```bash
sudo systemctl daemon-reload
sudo systemctl restart myapp
```

To safely customize a package-installed service (like `nginx` or `docker`) without touching `/lib/systemd/system/` or `/usr/lib/systemd/system/`:

```bash
# Opens an override file at /etc/systemd/system/nginx.service.d/override.conf
sudo systemctl edit nginx
```

*(Systemd automatically runs `daemon-reload` when you save and exit `systemctl edit`.)*

---

### 6. Managing System Targets (Runlevels)

**Permission:** `get-default` works as a normal user; `set-default` and `isolate` require `sudo`.

```bash
# Check the current boot target
systemctl get-default
```

**Expected Output:**

```text
multi-user.target
```

```bash
# Set the default boot target to server mode (no GUI)
sudo systemctl set-default multi-user.target
```

---

### 7. Inspecting Logs with `journalctl`

**Permission:** `sudo` recommended (required on RHEL/Rocky and for full system logs).

```bash
# Show the last 20 log lines for nginx without paging
sudo journalctl -u nginx -n 20 --no-pager

# Follow (live tail) logs for a custom app in real time (Ctrl+C to exit)
sudo journalctl -u myapp -f

# Show logs from the last 15 minutes with error priority or higher
sudo journalctl -u myapp --since "15 minutes ago" -p err

# Show all error logs from the current boot
sudo journalctl -b -p err
```

**Expected Output (`sudo journalctl -u myapp -n 5 --no-pager`):**

```text
Nov 26 13:20:01 app-01 systemd[1]: Started My Python Web API Service.
Nov 26 13:20:02 app-01 python[4812]: Listening on 0.0.0.0:8000
Nov 26 13:24:18 app-01 python[4812]: ERROR: Connection to RDS database timed out
Nov 26 13:24:18 app-01 systemd[1]: myapp.service: Main process exited, code=exited, status=1/FAILURE
Nov 26 13:24:23 app-01 systemd[1]: myapp.service: Scheduled restart job, restart counter is at 1.
```

**Useful `journalctl` options:**
- `-u <unit>`: Filter by a specific service (use `-u ssh` on Ubuntu/Debian, `-u sshd` on RHEL/Rocky).
- `-n <count>`: Show only the last `N` lines.
- `-f`: Stream new log lines live (like `tail -f`).
- `-b`: Show logs only from the current boot (`-b -1` shows the *previous* boot—great for diagnosing sudden reboots).
- `-p err`: Filter by log severity (`emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`).
- `--since` / `--until`: Time filters like `"2026-11-26 12:00:00"` or `"1 hour ago"`.

---

## Real-World DevOps Use Cases

### Scenario 1: Self-Healing Microservice on AWS EC2

**Context:** You provision an AWS EC2 instance (Ubuntu 24.04 or Rocky Linux 9) using Terraform and EC2 User Data to host an internal Python or Node.js API behind an Application Load Balancer (ALB).

**How systemd is used:**
1. Your User Data script or Ansible playbook places a unit file at `/etc/systemd/system/orders-api.service` configured with `User=appuser`, `EnvironmentFile=/etc/orders-api/env`, `Restart=on-failure`, and `RestartSec=5`.
2. Automation runs `systemctl daemon-reload` and `systemctl enable --now orders-api`.
3. **Production impact:**
   - If the EC2 instance scales out via an Auto Scaling Group or reboots after kernel patching, `orders-api` starts automatically before the ALB health check marks the instance healthy.
   - If an unexpected memory spike or uncaught error crashes the app at 3:00 AM, systemd automatically restarts it within 5 seconds.
   - All `stdout`/`stderr` JSON logs flow into `journald`, where the CloudWatch Agent or Fluent Bit forwards them to AWS CloudWatch Logs without custom log-rotation scripts.

---

### Scenario 2: Zero-Downtime Configuration Reloads & Cloud Agent Management

**Context:** You manage a fleet of production Nginx reverse proxies and Kubernetes worker nodes (`kubelet` and `containerd`) across AWS.

**How systemd is used:**
1. A DevOps pipeline pushes an updated TLS certificate or upstream routing rule to Nginx.
2. Before touching the running process, the pipeline validates syntax with `sudo nginx -t`, then runs `sudo systemctl reload nginx`. Nginx spawns new worker processes with the new config while existing workers finish serving active HTTP requests—**zero dropped traffic**.
3. On AWS EC2 instances, core cloud infrastructure daemons like `amazon-ssm-agent` (for AWS Systems Manager Session Manager access without open SSH ports), `chronyd` (time sync), and `node_exporter` (Prometheus metrics) are all monitored and kept alive by systemd.

---

## Troubleshooting

### 1. `Unit <name>.service could not be found.`

- **Why it happens:**
  - The service name differs between distributions (`apache2` on Ubuntu vs. `httpd` on RHEL/Rocky; `ssh` vs. `sshd`).
  - The package is not installed yet.
  - You created a new unit file in `/etc/systemd/system/` and forgot `daemon-reload`.
- **How to investigate & fix safely:**
  ```bash
  systemctl list-unit-files | grep -i apache
  sudo systemctl daemon-reload
  ```

### 2. Service Fails Immediately (`status=1/FAILURE` or `203/EXEC`)

- **Why it happens:**
  - `203/EXEC`: The binary path in `ExecStart=` does not exist, is a relative path, or lacks execute (`+x`) permissions.
  - `1/FAILURE`: Syntax error in app config, missing environment variable, or port already bound by another process.
- **How to investigate & fix safely:**
  1. Check full error logs: `sudo journalctl -xeu myapp.service -n 50 --no-pager`
  2. Verify the binary path exists and is executable: `ls -l /opt/myapp/app.py`
  3. Check if another process already holds the port: `sudo ss -tulpn | grep :8000`
  4. Test the app's config validator (for example, `sudo nginx -t` or `sudo sshd -t`) before restarting.

### 3. `Warning: The unit file... changed on disk`

- **Why it happens:** You edited a `.service` file directly, so systemd's in-memory copy is out of sync with disk.
- **How to fix safely:**
  ```bash
  sudo systemctl daemon-reload
  sudo systemctl restart myapp
  ```

### 4. Command Works in Terminal, Fails Under Systemd

- **Why it happens:**
  - Systemd runs with a minimal environment (no `~/.bashrc`, limited `$PATH`, no implied working directory).
  - On RHEL/Rocky Linux, **SELinux** blocks a service from reading non-standard paths or binding non-standard ports; on Ubuntu, **AppArmor** may block it.
- **How to investigate & fix safely:**
  - Always set `WorkingDirectory=` and use full paths in `ExecStart=`.
  - Check SELinux/AppArmor logs (`sudo journalctl -t setroubleshoot` or `sudo ausearch -m avc -ts recent`) and fix file contexts properly (`sudo restorecon -Rv /path`) instead of disabling security modules.

### 5. Root Disk Filling Up Due to `journald` Logs

- **Why it happens:** Chatty applications log heavily to `stdout`, and `journald` retains logs up to its default cap (often up to 10% of filesystem size, up to 4 GB).
- **How to investigate & fix safely:**
  ```bash
  # Check how much disk space journald is using
  journalctl --disk-usage

  # Safely shrink existing logs down to 500 MB
  sudo journalctl --vacuum-size=500M
  ```
  For a permanent limit, set `SystemMaxUse=500M` in `/etc/systemd/journald.conf` and run `sudo systemctl restart systemd-journald`.

---

## Best Practices

### Industry & Operational Practices

- **Never edit vendor unit files directly:** Leave `/lib/systemd/system/` and `/usr/lib/systemd/system/` untouched. Use `sudo systemctl edit <service>` (creates a drop-in `override.conf` in `/etc/systemd/system/`) or put custom units in `/etc/systemd/system/`.
- **Always validate config before reloading:** Run `sudo nginx -t && sudo systemctl reload nginx` so a typo doesn't break a running production service.
- **Use `enable --now` consistently:** Prevents the classic outage where a service works today and vanishes after a reboot.
- **Prefer `Restart=on-failure` with `RestartSec=5`:** Gives transient failures time to recover without burning 100% CPU in a tight crash loop.

### Security Considerations

- **Least privilege (`User=` / `Group=`):** Never run application services as `root` unless they strictly need privileged operations (and even then, drop privileges or use `AmbientCapabilities`).
- **Protect secrets:** Unit files under `/etc/systemd/system/` are typically world-readable. Put API keys and database passwords in a separate `EnvironmentFile=` owned by `root` (or the service user) with `chmod 600`.
- **Harden custom units:** Use systemd sandboxing options such as `NoNewPrivileges=true`, `PrivateTmp=true`, and `ProtectSystem=strict` where compatible.
- **Keep SELinux/AppArmor enforced:** Troubleshoot policy denials rather than turning off host-level security controls.

### Mistakes Beginners Should Avoid

- **Confusing `start` with `enable`:** Starting a service does not make it survive an EC2 reboot; enabling a service does not start it right now.
- **Forgetting `sudo systemctl daemon-reload`:** Wondering why unit file edits had no effect.
- **Using `kill -9` on a systemd service:** If `Restart=always` or `on-failure` is set, systemd sees an unexpected death and immediately spawns a replacement. Use `sudo systemctl stop <service>` instead.
- **Using `chmod 777` to fix permission errors:** Grant proper ownership (`chown`) or group read access (`chmod 640`/`750`) to the specific `User=` defined in the unit file.

---

## Interview Preparation

### 1. What is the difference between `systemctl start` and `systemctl enable`?

**Answer:** `systemctl start` launches the service immediately in the current runtime session, but it will **not** start automatically after a reboot. `systemctl enable` creates a symbolic link in the target's `.wants/` directory (e.g., `/etc/systemd/system/multi-user.target.wants/`) so the service starts at boot, but it does **not** start it right now. To do both at once, run `sudo systemctl enable --now <service>`.

### 2. How does `systemctl reload` differ from `systemctl restart`?

**Answer:** `restart` completely stops the service and starts a fresh process, temporarily interrupting active connections. `reload` sends a signal (commonly `SIGHUP`) telling the service to re-read its configuration files gracefully without dropping active connections. In production, always prefer `reload` (after validating config syntax, e.g., `nginx -t`) for zero-downtime config changes, and use `restart` only when changing binaries, ports, or unit file settings.

### 3. Why did Linux distributions move from SysVinit to systemd?

**Answer:** SysVinit executed shell scripts sequentially, causing slow boot times, lacked native crash auto-restart, relied on fragile `.pid` files to track processes, and stored logs inconsistently across `/var/log/`. Systemd starts independent services in parallel, tracks every child process reliably with Linux `cgroups`, supports declarative unit files with built-in restart policies (`Restart=on-failure`), and centralizes logs in `journald`.

### 4. Scenario: You create `/etc/systemd/system/api.service` on an EC2 instance and run `sudo systemctl start api`. Everything works. Two weeks later, AWS reboots the host for maintenance and the API is down. Also, when you add a new `EnvironmentFile=` line to the unit file and run `sudo systemctl restart api`, the new variables aren't loaded. What happened?

**Answer:** Two separate mistakes occurred:
1. The service was **started** (`start`), not **enabled** (`enable`), so systemd did not launch it after the EC2 reboot. Fix: `sudo systemctl enable --now api`.
2. After editing `api.service`, `sudo systemctl daemon-reload` was not run, so systemd restarted the service using its cached old unit definition. Fix: run `sudo systemctl daemon-reload` first, then `sudo systemctl restart api`.

### 5. Scenario: A production service shows `Active: activating (auto-restart)` and `status=203/EXEC` in `systemctl status`. How do you investigate and fix it?

**Answer:** Exit code `203/EXEC` means systemd could not execute the command specified in `ExecStart=`. I would:
1. Run `sudo journalctl -xeu <service> -n 30 --no-pager` and `systemctl cat <service>` to see the exact `ExecStart=` path and error message.
2. Check that the binary/script exists at that exact absolute path, has execute permissions (`+x`), and has a valid shebang (`#!/usr/bin/env python3` or `#!/bin/bash`) if it is a script.
3. Verify the `User=` configured in `[Service]` has traverse (`+x`) and read permissions on the directory and file, and check SELinux/AppArmor logs if running on RHEL/Rocky or Ubuntu with strict profiles.
4. Fix the path, permissions, or unit file, run `sudo systemctl daemon-reload`, and restart the service.

---

## Quick Revision

### Key Takeaways

- **Systemd is PID 1**: It boots Linux in parallel, tracks services using `cgroups`, and auto-restarts crashed apps.
- **`start` = now; `enable` = at boot.** Use `sudo systemctl enable --now <service>` to do both.
- **Customizations go in `/etc/systemd/system/`** (or via `sudo systemctl edit <service>`). Never edit `/lib/` or `/usr/lib/`.
- **Always run `sudo systemctl daemon-reload`** after creating or editing a unit file.
- **Use `journalctl -xeu <service>`** as your first stop when a service fails to start.

### Commands Cheat Sheet

| Task | Command | Sudo? | Distro Notes |
| :--- | :--- | :--- | :--- |
| Check service status | `systemctl status <svc>` | Optional | `ssh` / `apache2` (Ubuntu) vs `sshd` / `httpd` (RHEL/Rocky) |
| Start & enable at boot | `sudo systemctl enable --now <svc>` | Yes | Same on all modern distros |
| Stop & disable at boot | `sudo systemctl disable --now <svc>` | Yes | Same on all modern distros |
| Graceful config reload | `sudo systemctl reload <svc>` | Yes | Falls back to `reload-or-restart` if needed |
| Full restart | `sudo systemctl restart <svc>` | Yes | Briefly drops connections |
| Apply unit file edits | `sudo systemctl daemon-reload` | Yes | Required after editing `.service` files |
| Override package unit | `sudo systemctl edit <svc>` | Yes | Creates `/etc/systemd/system/<svc>.d/override.conf` |
| List failed services | `systemctl --failed` | No | Shows broken units quickly |
| View service logs | `sudo journalctl -xeu <svc>` | Yes* | *Normal user works on Ubuntu if in `adm`/`systemd-journal` |
| Tail live service logs | `sudo journalctl -u <svc> -f` | Yes* | Press `Ctrl+C` to stop following |
| Check default target | `systemctl get-default` | No | Servers should use `multi-user.target` |

### What to Remember for Actual DevOps Work

- In cloud deployments (AWS EC2 User Data, AMIs, Ansible, Terraform), always ensure application services run under a **dedicated non-root user**, load secrets via a root-protected **`EnvironmentFile=`**, specify **`Restart=on-failure`**, and are **enabled** for `multi-user.target` so Auto Scaling and instance reboots never leave services offline.
