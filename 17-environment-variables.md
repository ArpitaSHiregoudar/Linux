# Environment Variables and Shell Configuration
> Store configuration outside application code and customize how your Linux shell locates and runs programs on EC2.

---

## 1. Introduction
- **Environment Variables** are dynamic `KEY=VALUE` pairs stored in memory that configure how Linux and applications behave (e.g., `PATH`, `HOME`, `APP_ENV`).
- **Shell Variables** exist only in the current shell session; **Environment Variables** (created with `export`) are inherited by child processes and apps.
- **`PATH`** is a colon-separated list of directories Linux searches when you type a command without its full path.
- **Shell Configuration Files** (`.bashrc`, `.bash_profile`, `.profile`, `/etc/environment`) load variables automatically when you log in or open a terminal.
- **Analogy:** Think of environment variables as sticky notes on an office wall—every worker (application) spawned in that room reads the same `DB_HOST` or `PORT` note without hardcoding it in their handbook (source code).

---

## 2. Why Is It Needed?
- **Twelve-Factor App Security:** Keeps database URLs, API endpoints, and feature flags out of Git repositories and application source code.
- **Multi-Environment Deployments:** Run the exact same app binary or Docker container in `dev`, `staging`, and `prod` on EC2 by changing only environment variables.
- **Custom Tool Discovery:** Ensures newly installed DevOps binaries (like `/usr/local/bin/terraform` or `~/.local/bin/aws`) run from any directory via `PATH`.
- **Non-Interactive & Service Consistency:** Ensures SSH sessions, cron jobs, and `systemd` services on EC2 load predictable settings.

---

## 3. How It Works
1. **SSH Login Shell Starts:** When you SSH into EC2, Bash starts as a **login shell** and reads system-wide settings first, then user-specific startup files.
2. **PAM & System Files Load:** `/etc/environment` is read by PAM (`pam_env`) for all users before the shell starts, followed by `/etc/profile`.
3. **User Files Load:**
   - **Amazon Linux 2023:** Reads `~/.bash_profile` → which sources `~/.bashrc`.
   - **Ubuntu:** Reads `~/.profile` (if `~/.bash_profile` does not exist) → which sources `~/.bashrc`.
4. **Process Inheritance:** Variables marked with `export` are copied into the environment of any child process (Node.js, Python, Java) launched from that shell.

```text
SSH Login to EC2
   │
   ├─► /etc/environment        (System-wide KEY=VALUE via PAM; no "export")
   ├─► /etc/profile            (System-wide login script)
   │
   └─► User Login File:
         ├── AL2023: ~/.bash_profile ──► ~/.bashrc
         └── Ubuntu: ~/.profile      ──► ~/.bashrc  (skips ~/.profile if ~/.bash_profile exists!)
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `printenv` / `env` | Lists all exported environment variables | No |
| `echo $VAR_NAME` | Prints the value of a single variable | No |
| `export VAR=value` | Creates an env var inherited by child processes | No |
| `unset VAR_NAME` | Removes a variable from the current shell | No |
| `which <cmd>` | Shows the full path of a command found in `PATH` | No |
| `source ~/.bashrc` | Reloads shell config file in the current session | No |
| `sudo nano /etc/environment` | Edits system-wide environment variables | Yes |

### Viewing Variables and `PATH`
```bash
# Display a specific environment variable
echo "$USER"
printenv HOME

# Inspect directories searched for executables
echo "$PATH"
which python3
```
Expected output:
```text
ec2-user
/home/ec2-user
/home/ec2-user/.local/bin:/home/ec2-user/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin
/usr/bin/python3
```
- **OS Difference:** On Ubuntu, the default user is `ubuntu` and `HOME` is `/home/ubuntu`; `PATH` includes `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin`.

### Exporting, Testing Inheritance, and Unsetting
```bash
# Local shell variable (NOT visible to child processes)
LOCAL_VAR="only-here"

# Exported environment variable (visible to child processes)
export APP_ENV="production"

# Verify inside a child shell process
bash -c 'echo "LOCAL=$LOCAL_VAR | APP_ENV=$APP_ENV"'

# Remove the variable
unset APP_ENV
```
Expected output:
```text
LOCAL= | APP_ENV=production
```

### Key Flags and Syntax Rules
| Syntax / Option | Purpose |
|----------------|---------|
| `export VAR="value"` | Sets and exports variable for current session + child processes |
| `export PATH="$PATH:/new/dir"` | Appends `/new/dir` to existing `PATH` (always quote `$PATH`) |
| `source file` or `. file` | Runs config file in current shell so changes apply immediately |
| `env -i bash` | Starts a clean shell with an empty environment (useful for debugging) |
| `sudo -E <cmd>` | Preserves user environment variables when running `sudo` (if `sudoers` allows) |

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Shell vs. Environment Variables (Process Inheritance)
1. Set one local variable and one exported variable, then launch a Python or Bash child process to see which survives:
```bash
APP_PORT=8080
export APP_ENV=staging
python3 -c 'import os; print("PORT:", os.getenv("APP_PORT"), "| ENV:", os.getenv("APP_ENV"))'
```
Expected output:
```text
PORT: None | ENV: staging
```
- **What this teaches:** Apps started on EC2 only see variables that were `export`ed.

### Exercise 2: Persist an App Variable in `.bashrc`
1. Append an exported variable to `~/.bashrc` and reload it without logging out:
```bash
echo 'export APP_MODE="ec2-demo"' >> ~/.bashrc
source ~/.bashrc
printenv APP_MODE
```
Expected output:
```text
ec2-demo
```
- **What this teaches:** Variables in memory disappear on logout; `~/.bashrc` persists them for your user, and `source` applies them immediately.
- **OS Difference:** On Ubuntu, non-interactive SSH commands (e.g., `ssh ubuntu@ip 'printenv APP_MODE'`) hit an early exit at the top of `~/.bashrc` and will print nothing—use `/etc/environment` or `~/.profile` for non-interactive shells.

### Exercise 3: Add a Custom Scripts Directory to `PATH`
1. Create a local `~/my-scripts` directory, add a test script, and register it in `PATH`:
```bash
mkdir -p ~/my-scripts
cat << 'EOF' > ~/my-scripts/healthcheck
#!/bin/bash
echo "EC2 host $(hostname) is healthy"
EOF
chmod +x ~/my-scripts/healthcheck
```
2. Persist the updated `PATH` in the login config file:
```bash
# Amazon Linux 2023:
echo 'export PATH="$PATH:$HOME/my-scripts"' >> ~/.bash_profile && source ~/.bash_profile

# Ubuntu (use ~/.profile instead of ~/.bash_profile):
# echo 'export PATH="$PATH:$HOME/my-scripts"' >> ~/.profile && source ~/.profile
```
3. Run `healthcheck` from `/tmp`:
```bash
cd /tmp && healthcheck
```
Expected output:
```text
EC2 host ip-172-31-xx-xx is healthy
```
- **What this teaches:** Updating `PATH` lets you execute custom DevOps CLI tools from any directory.

### Exercise 4: System-Wide Variables via `/etc/environment`
1. Back up `/etc/environment` and add a system-wide variable (note: **no `export` keyword**):
```bash
sudo cp /etc/environment /etc/environment.bak
echo 'DEPLOY_REGION="us-east-1"' | sudo tee -a /etc/environment
```
2. Log out and SSH back in from PowerShell, then verify:
```bash
exit
```
```powershell
# Reconnect from PowerShell, then check on EC2
ssh -i "your-key.pem" ec2-user@your-ec2-public-ip "printenv DEPLOY_REGION"
```
Expected output:
```text
us-east-1
```
- **What this teaches:** `/etc/environment` applies to all users and non-interactive SSH commands on both Amazon Linux 2023 and Ubuntu.

### Cleanup (Restore Configs & Avoid Extra Resources)
```bash
# Restore /etc/environment
sudo mv /etc/environment.bak /etc/environment

# Remove test directory and lines added to startup files
rm -rf ~/my-scripts
sed -i '/APP_MODE=/d' ~/.bashrc
sed -i '/my-scripts/d' ~/.bash_profile ~/.profile 2>/dev/null || true
```
- Stop or terminate your EC2 instance in the AWS Console if you are done practicing to avoid hourly charges.

---

## 6. Real-World DevOps Usage
- **Systemd Services (Node.js / Python / Go):** Production services on EC2 do not read `~/.bashrc`; instead, use `Environment=` or `EnvironmentFile=/etc/myapp/app.env` inside `/etc/systemd/system/myapp.service`.
- **Docker & Docker Compose:** Containers receive config via `docker run -e DB_HOST=...` or `--env-file .env`, keeping container images immutable across environments.
- **Jenkins / GitHub Actions CI/CD:** Pipelines inject build variables (`BUILD_NUMBER`, `DEPLOY_ENV`) and masked secrets into shell steps via environment variables rather than command-line flags (which appear in `ps aux`).
- **Nginx & Ansible:** Ansible playbooks pass environment variables per task using the `environment:` block (e.g., proxy settings `HTTP_PROXY`), and Nginx `fastcgi_param` / `uwsgi_param` forwards variables to backend workers.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `-bash: terraform: command not found` | Binary directory is missing from `PATH`, or `PATH` was overwritten instead of appended | Run `export PATH="$PATH:/usr/local/bin"` and check `/etc/profile` or `~/.bashrc` for `PATH=/dir` missing `$PATH:` |
| App started via `systemd` cannot see variables in `~/.bashrc` | `systemd` runs services in a clean environment and ignores user shell dotfiles | Add `EnvironmentFile=/etc/app.env` in the `[Service]` unit file, then run `sudo systemctl daemon-reload && sudo systemctl restart <service>` |
| Variables added to `~/.bash_profile` work on AL2023, break `~/.profile` on Ubuntu | Creating `~/.bash_profile` causes Bash to ignore `~/.profile` on Ubuntu | Put login `PATH` edits in `~/.profile` on Ubuntu, or source `~/.profile` inside `~/.bash_profile` |
| Syntax error on login after editing `/etc/environment` | Used `export KEY=VAL` or `$PATH` variable expansion in `/etc/environment` | `/etc/environment` only accepts static `KEY="VALUE"` pairs (not a shell script); remove `export` and `$VAR` expansions |
| `sudo mycmd` fails with `command not found` or missing env var | `sudo` resets `PATH` (`secure_path`) and strips user env vars (`env_reset`) | Pass variable explicitly (`sudo APP_ENV=prod mycmd`), use full binary path, or use `sudo -E` if allowed |

---

## 8. Interview Questions

**Beginner:**
1. **Q:** What is the difference between `VAR=123` and `export VAR=123`?
   **A:** `VAR=123` creates a shell variable visible only in the current shell. `export VAR=123` makes it an environment variable inherited by child processes.

2. **Q:** What happens if you run `export PATH=/opt/app/bin` instead of `export PATH=$PATH:/opt/app/bin`?
   **A:** You overwrite `PATH` completely, so basic commands like `ls`, `cat`, and `vim` will fail with `command not found` until you restore `PATH` or open a new session.

3. **Q:** Why do changes in `~/.bashrc` not take effect immediately after saving the file?
   **A:** `~/.bashrc` is only read when a shell starts. You must run `source ~/.bashrc` (or start a new shell) to load the changes into the current session.

**Intermediate:**
4. **Q:** You exported `DB_HOST` in `~/.bashrc` on an Ubuntu EC2 instance. It works when you SSH in interactively, but fails when Jenkins runs `ssh ubuntu@ec2-ip "./deploy.sh"`. Why, and how do you fix it?
   **A:** Ubuntu's `~/.bashrc` exits early for non-interactive shells (`ssh host "cmd"`), and `deploy.sh` never gets `DB_HOST`. Fix it by placing `DB_HOST` in `/etc/environment` (system-wide) or sourcing an env file inside `deploy.sh` / `systemd` `EnvironmentFile`.

5. **Q:** Why should you avoid passing secrets via command-line arguments (`./app --api-key=secret`) and instead use environment variables or secret managers?
   **A:** Command-line arguments are visible to all users on the host via `ps aux` or `/proc/<pid>/cmdline`, whereas process environment variables in `/proc/<pid>/environ` are restricted to the owning user (and `root`).

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `export` | Promotes a shell variable to an environment variable for child processes |
| `PATH` | Colon-separated directories searched for executable commands |
| `~/.bashrc` | Runs for interactive non-login shells (aliases, functions, prompt, user env) |
| `~/.bash_profile` / `~/.profile` | Runs once at login (AL2023 uses `.bash_profile`; Ubuntu defaults to `.profile`) |
| `/etc/environment` | System-wide `KEY=VALUE` pairs loaded by PAM (no `export`, no `$VAR` expansion) |
| `source <file>` | Applies config file changes immediately in the current shell |

**Must-remember commands:**
```bash
printenv                   # List all exported environment variables
export PATH="$PATH:/dir"   # Append a directory to PATH safely
source ~/.bashrc           # Reload shell configuration immediately
```

---
*Topic 17 of 20 | Linux Fundamentals for DevOps*
