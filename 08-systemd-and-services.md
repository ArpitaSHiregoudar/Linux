# Systemd and Service Management
> Manage background applications (services), startup behavior, custom unit files, and system logs on Linux using `systemd`, `systemctl`, and `journalctl`.

---

## 1. Introduction
- **Daemon (Service):** A background program (like a web server or container engine) that runs continuously without user interaction.
- **systemd:** The modern Linux init system and service manager — it is always the first process (`PID 1`) started by the kernel at boot.
- **Unit File:** A plain-text configuration file (`.service`, `.socket`, `.timer`) that tells `systemd` how to start, stop, and restart a resource.
- **systemctl:** The primary CLI command used to control `systemd` and manage services.
- **journalctl:** The CLI tool used to read centralized logs collected by `systemd-journald`.

> 💡 **Analogy:** Think of `systemd` as an airport air traffic controller (`PID 1`). It decides which planes (services) take off at boot, monitors them mid-flight, restarts them if they crash, and keeps a flight recorder (`journald`) for every event.

---

## 2. Why Is It Needed?
- **Reliable Boot & Startup Order:** Ensures dependencies (like networking) are ready before starting cloud applications (like Nginx or Docker) after an EC2 reboot.
- **Self-Healing Services:** Automatically restarts crashed production processes (`Restart=always`) without manual SSH intervention.
- **Standardized Control:** Provides one consistent interface (`systemctl`) across Amazon Linux 2023, Ubuntu, RHEL, and Debian.
- **Centralized Logging:** Captures `stdout` and `stderr` from every service into `journald`, simplifying debugging during outages and CI/CD deployments.

---

## 3. How It Works
1. The Linux kernel boots and launches `/sbin/init` (symlinked to `systemd`) as **PID 1**.
2. `systemd` reads the default boot target (usually `multi-user.target` on EC2 servers, equivalent to non-GUI server mode).
3. `systemd` reads `.service` unit files from `/etc/systemd/system/` (custom/admin) and `/usr/lib/systemd/system/` or `/lib/systemd/system/` (package defaults).
4. It resolves dependencies (`After=`, `Wants=`) and starts required services in parallel for fast EC2 boot times.
5. While services run, `systemd-journald` captures their logs and `systemctl` sends control signals to `systemd` over D-Bus.

```
Kernel Boot ──▶ systemd (PID 1) ──▶ multi-user.target
                                         │
                 ┌───────────────────────┼───────────────────────┐
                 ▼                       ▼                       ▼
           sshd.service            nginx.service          docker.service
                 │                       │                       │
                 └───────────────────────┴───────────────────────┘
                                         │
                                         ▼
                                 systemd-journald (read via journalctl)
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `systemctl status <service>` | Shows service state, PID, memory, and recent logs | No |
| `systemctl start <service>` | Starts a service immediately (current session only) | Yes |
| `systemctl stop <service>` | Stops a running service immediately | Yes |
| `systemctl restart <service>` | Stops and starts a service (drops active connections) | Yes |
| `systemctl reload <service>` | Reloads config without dropping active connections | Yes |
| `systemctl enable <service>` | Configures service to start automatically on boot | Yes |
| `systemctl disable <service>` | Prevents service from starting automatically on boot | Yes |
| `systemctl enable --now <service>` | Enables on boot AND starts immediately | Yes |
| `systemctl daemon-reload` | Reloads `systemd` after editing/creating unit files | Yes |
| `journalctl -u <service>` | Views logs for a specific service | Yes (or `adm`/`systemd-journal` group) |

### Service Lifecycle & Status

```bash
# Start Nginx immediately and enable it on boot in one command
sudo systemctl enable --now nginx

# Check current status of Nginx
systemctl status nginx
```
Expected output (realistic format):
```text
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
     Active: active (running) since Tue 2026-12-01 01:15:20 UTC; 10s ago
   Main PID: 2145 (nginx)
      Tasks: 3 (limit: 1114)
     Memory: 3.2M
        CPU: 18ms
     CGroup: /system.slice/nginx.service
             ├─2145 "nginx: master process /usr/sbin/nginx"
             └─2146 "nginx: worker process"
```

```bash
# Reload config cleanly (e.g., after editing /etc/nginx/nginx.conf)
sudo systemctl reload nginx

# Check if a service is running or enabled (useful in scripts — exit code 0 if true)
systemctl is-active nginx
systemctl is-enabled nginx
```
Expected output:
```text
active
enabled
```

### Viewing Logs with `journalctl`

```bash
# View last 20 log lines for Nginx and follow live logs
sudo journalctl -u nginx -n 20 -f

# View logs for Docker from the last 15 minutes
sudo journalctl -u docker --since "15 minutes ago"
```
Expected output (realistic format):
```text
Dec 01 01:15:20 ip-172-31-10-5 systemd[1]: Starting nginx.service - The nginx HTTP and reverse proxy server...
Dec 01 01:15:20 ip-172-31-10-5 systemd[1]: Started nginx.service - The nginx HTTP and reverse proxy server.
```

### Key Flags & Unit File Directories

| Flag / Path | Meaning |
|-------------|---------|
| `--now` | Combines `enable`/`disable` with `start`/`stop` |
| `-u <unit>` | Filter `journalctl` output by a specific unit (e.g., `nginx`) |
| `-f` | Follow logs in real time (like `tail -f`) |
| `-n <num>` | Show the last `<num>` log lines |
| `-b` | Show logs from the current boot only (`-b -1` for previous boot) |
| `-p err` | Filter logs by priority (`err`, `warning`, `crit`) |
| `/etc/systemd/system/` | Custom unit files created by admins (highest priority) |
| `/usr/lib/systemd/system/` | Package-installed unit files (Amazon Linux 2023; Ubuntu uses `/lib/systemd/system/`) |

### Amazon Linux 2023 vs Ubuntu Differences

| Behavior | Amazon Linux 2023 | Ubuntu (22.04 / 24.04) |
|----------|-------------------|------------------------|
| **After installing a package** | Services stay **stopped & disabled** by default (`preset: disabled`) | Services usually **auto-start & auto-enable** immediately after `apt install` |
| **SSH service name** | `sshd` (`systemctl status sshd`) | `ssh` (`systemctl status ssh`) |
| **Default package unit path** | `/usr/lib/systemd/system/` | `/lib/systemd/system/` |

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Install, Start, and Enable Nginx
1. Install Nginx using your distro's package manager:
   ```bash
   # Amazon Linux 2023
   sudo dnf install -y nginx

   # Ubuntu
   sudo apt update && sudo apt install -y nginx
   ```
2. Check its status right after installation (notice it is `inactive` on AL2023, `active` on Ubuntu):
   ```bash
   systemctl status nginx --no-pager
   ```
3. Start and enable Nginx so it survives an EC2 reboot:
   ```bash
   sudo systemctl enable --now nginx
   systemctl is-active nginx
   systemctl is-enabled nginx
   ```
   Expected output:
   ```text
   active
   enabled
   ```
4. Verify Nginx responds locally on port 80:
   ```bash
   curl -I http://localhost
   ```
   Expected output:
   ```text
   HTTP/1.1 200 OK
   Server: nginx/...
   ```
   - **What this teaches:** Installing a package does not guarantee it runs on boot on RHEL/AL2023; `enable --now` handles both runtime and boot persistence.

### Exercise 2: Inspect Service Logs with `journalctl`
1. Stop Nginx, trigger a manual request, and watch the service logs:
   ```bash
   sudo systemctl stop nginx
   sudo systemctl start nginx
   sudo journalctl -u nginx -n 10 --no-pager
   ```
   Expected output:
   ```text
   Dec 01 01:22:10 ip-172-31-10-5 systemd[1]: Stopping nginx.service...
   Dec 01 01:22:10 ip-172-31-10-5 systemd[1]: Stopped nginx.service.
   Dec 01 01:22:15 ip-172-31-10-5 systemd[1]: Starting nginx.service...
   Dec 01 01:22:15 ip-172-31-10-5 systemd[1]: Started nginx.service.
   ```
2. Filter only error-level logs across the system for the current boot:
   ```bash
   sudo journalctl -b -p err --no-pager
   ```
   - **What this teaches:** How to trace service lifecycle events and isolate boot/runtime errors without hunting through `/var/log/`.

### Exercise 3: Create a Custom Systemd Service (Auto-Restarting App)
1. Create a simple custom unit file in `/etc/systemd/system/hello-app.service` that runs Python's built-in HTTP server on port `8080`:
   ```bash
   sudo tee /etc/systemd/system/hello-app.service > /dev/null <<'EOF'
   [Unit]
   Description=Simple Python Demo Web Service
   After=network.target

   [Service]
   Type=simple
   User=nobody
   WorkingDirectory=/tmp
   ExecStart=/usr/bin/python3 -m http.server 8080
   Restart=always
   RestartSec=3

   [Install]
   WantedBy=multi-user.target
   EOF
   ```
2. Reload `systemd`, start the service, and test it:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now hello-app
   systemctl status hello-app --no-pager
   curl -I http://localhost:8080
   ```
   Expected output:
   ```text
   HTTP/1.0 200 OK
   Server: SimpleHTTP/... Python/3...
   ```
3. Simulate a crash by killing the process and verify `systemd` restarts it automatically:
   ```bash
   sudo pkill -f "http.server 8080"
   sleep 4
   systemctl status hello-app --no-pager
   ```
   - **What this teaches:** How production apps (Node.js, Go, Python, Java) are registered as self-healing services using `[Unit]`, `[Service]`, and `[Install]` sections.

### Exercise 4: Cleanup (Avoid Unwanted AWS Charges)
1. Stop and remove the custom service and Nginx if you are done practicing:
   ```bash
   sudo systemctl disable --now hello-app
   sudo rm -f /etc/systemd/system/hello-app.service
   sudo systemctl daemon-reload

   sudo systemctl disable --now nginx
   # AL2023: sudo dnf remove -y nginx
   # Ubuntu: sudo apt remove -y nginx
   ```
2. **AWS Console Reminder:** Stop or terminate your EC2 instance in the AWS Console when finished to avoid ongoing compute and Elastic IP charges.

---

## 6. Real-World DevOps Usage
- **Container Runtimes (Docker / containerd):** DevOps engineers enable `docker.service` on EC2 worker nodes so containers restart automatically if the instance reboots.
- **CI/CD Agents (Jenkins / GitHub Actions Runner):** Self-hosted runners on EC2 are installed as `systemd` services with `Restart=always` so build pipelines never stall after transient crashes.
- **Zero-Downtime Config Updates (Nginx):** Configuration management tools like **Ansible** and **Terraform user-data** run `systemctl reload nginx` after updating reverse-proxy configs so active user connections are not dropped.
- **Immutable AMI Baking (Packer):** During Golden AMI builds, `systemctl enable <app>` is baked into the image so newly launched Auto Scaling Group instances boot ready to serve traffic.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `Unit nginx.service could not be found.` | Package isn't installed or unit name is wrong (e.g., `ssh` vs `sshd`) | Install the package or search units with `systemctl list-unit-files \| grep <name>` |
| `Job for nginx.service failed because the control process exited with error code.` | Syntax error in config file or port 80 already in use | Run `sudo journalctl -xeu nginx` and `sudo nginx -t` to find the exact error line |
| `Warning: The unit file... changed on disk. Run 'systemctl daemon-reload'` | Edited a `.service` file without telling `systemd` | Run `sudo systemctl daemon-reload` then `sudo systemctl restart <service>` |
| `Failed to start <service>: Unit <service>.service is masked.` | Unit was symlinked to `/dev/null` to block starting it | Run `sudo systemctl unmask <service>` then `sudo systemctl start <service>` |
| Service works now, but is down after EC2 reboot | `systemctl start` was run without `systemctl enable` | Run `sudo systemctl enable <service>` so it starts on boot |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `systemctl start` and `systemctl enable`?
   A: `start` launches the service immediately for the current session only; `enable` creates a symlink so the service starts automatically at boot (it does not start it immediately unless `--now` is added).

2. Q: What is the difference between `systemctl restart` and `systemctl reload`?
   A: `restart` stops and starts the process (new PID, drops active connections); `reload` instructs the running process to re-read its configuration file gracefully without dropping connections.

3. Q: Which command shows the logs of a failing `systemd` service?
   A: `sudo journalctl -u <service-name> -xe` shows detailed recent logs and error explanations for that specific unit.

**Intermediate:**
4. Q: You updated `/etc/systemd/system/myapp.service` to change a startup flag and ran `systemctl restart myapp`, but the app still uses the old flag. Why?
   A: `systemd` caches unit files in memory. You must run `sudo systemctl daemon-reload` before `sudo systemctl restart myapp` for changes on disk to take effect.

5. Q: On an EC2 instance, a custom Python API crashes occasionally under heavy load. How do you configure `systemd` to recover it automatically?
   A: Add `Restart=always` (or `Restart=on-failure`) and `RestartSec=5` under the `[Service]` section of its `.service` file, then run `sudo systemctl daemon-reload`.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `systemd` | `PID 1` init system that boots Linux and manages services |
| `systemctl` | CLI to start, stop, restart, reload, enable, and inspect units |
| `journalctl` | CLI to query and tail centralized `systemd` service logs |
| Unit files | `.service` definitions in `/etc/systemd/system/` (custom) and `/usr/lib/systemd/system/` (packages) |
| `daemon-reload` | Required after creating or editing any unit file on disk |

**Must-remember commands:**
```bash
sudo systemctl enable --now nginx   # Start service now and auto-start on boot
systemctl status nginx              # Check running state, PID, and recent logs
sudo systemctl reload nginx         # Apply config changes without dropping connections
sudo systemctl daemon-reload        # Reload systemd after editing a .service file
sudo journalctl -u nginx -f         # Follow live logs for a specific service
```

---
*Topic 08 of 20 | Linux Fundamentals for DevOps*
