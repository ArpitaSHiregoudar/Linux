# Environment Variables and Shell Configuration

Dynamic key-value settings and startup scripts that control how your Linux shell, commands, and applications behave.

---

## What is it?

Think of **environment variables** like sticky notes pinned to your office desk. Whenever a worker (a program or command) sits down at your desk to do a job, they read those notes to know the basics—where your home folder is, which language to use, where to find tools, or which server environment (`staging` or `production`) they are working in.

**Shell configuration files** (like `~/.bashrc` and `/etc/profile`) are the morning setup checklists that automatically put those sticky notes back on your desk every time you log in or open a terminal.

### Important Technical Terms

- **Shell Variable (Local Variable):** A variable created inside your current shell session (e.g., `PORT=8080`). Only the current shell knows about it; programs you launch from it do not inherit it.
- **Environment Variable:** A variable marked with `export` (e.g., `export PORT=8080`) so that both your shell and any **child processes** (scripts, Python apps, compilers, `aws` CLI) inherit a copy of it.
- **`PATH`:** A colon-separated (`:`) list of directories the shell searches—from left to right—whenever you type a command name like `ls`, `git`, or `python3`.
- **`HOME`:** The absolute path to the current user's personal home directory (for example, `/home/ubuntu` or `/root`). Shortcuts like `~` expand to `$HOME`.
- **`USER`:** The username of the currently logged-in user (for example, `ubuntu`, `ec2-user`, or `root`).
- **Session (Temporary) Variable:** An environment variable set in your terminal with `export`. It works immediately, but disappears as soon as you close the terminal or log out.
- **Persistent Variable:** A variable saved inside a configuration file (such as `~/.bashrc` or `/etc/profile.d/app.sh`) so it reloads automatically on future logins or terminal sessions.
- **Sourcing (`source` or `.`):** Executing a file inside your **current** shell process instead of a child shell, so changes take effect immediately without logging out.

---

## Why is it needed?

Without environment variables and shell configuration files, Linux systems and applications would break or require painful manual setup every time you ran a command.

1. **Running commands without typing full paths:** Instead of typing `/usr/local/bin/terraform` or `/usr/bin/python3` every time, `PATH` lets you simply type `terraform` or `python3`.
2. **Separating configuration from code (12-Factor App):** In DevOps, you deploy the exact same application code to dev, staging, and production. Environment variables (`DB_HOST`, `APP_ENV`, `LOG_LEVEL`) change the app's behavior without editing source code.
3. **Keeping sensitive data out of Git:** API endpoints, database hosts, or runtime flags stay on the server or in a secrets manager rather than hardcoded inside committed files.
4. **Consistent server setup across teams:** Administrators configure system-wide defaults (Java home, proxy settings, custom CLI paths, audit history timestamps) once in `/etc/profile.d/` so every user and tool gets the same baseline.

---

## How does it work?

When you start a Bash session, Linux loads configuration files in a specific order depending on **how** you started the shell:

- **Login shell** (SSH connection, `su - username`, `bash -l`): Reads system-wide profile files first, then the user's personal login profile.
- **Non-login interactive shell** (opening a new terminal tab in a GUI, running `bash`): Skips login files and reads interactive rc files (`~/.bashrc`).
- **Non-interactive shell** (cron jobs, systemd services, `ssh user@host "command"`): Skips `~/.bashrc` and `~/.bash_profile` completely unless explicitly sourced.

```mermaid
flowchart TD
    Start["User starts a Bash shell"] --> LoginCheck{"Is it a login shell? (SSH, su -, bash -l)"}

    LoginCheck -- "Yes (Login)" --> EtcProfile["1. Reads /etc/profile and /etc/profile.d/*.sh"]
    EtcProfile --> UserProfile{"2. Reads FIRST found: ~/.bash_profile, ~/.bash_login, or ~/.profile"}
    UserProfile --> SourcesBashrc["Usually sources ~/.bashrc"]

    LoginCheck -- "No (Non-login interactive)" --> Bashrc["Reads ~/.bashrc (and /etc/bash.bashrc or /etc/bashrc)"]

    SourcesBashrc --> Child["User runs a command or script"]
    Bashrc --> Child
    Child --> Inherit["Child process receives a COPY of all exported variables"]
```

### How Parent-to-Child Inheritance Works

1. You run `export APP_ENV=production` in your terminal (parent shell).
2. You run `./deploy.sh` or `python3 app.py` (child process).
3. Linux copies all **exported** variables into the child process's memory.
4. If the child process changes `APP_ENV=staging`, **only the child's copy changes**. When the child exits, your parent shell still has `APP_ENV=production`.
5. Running `source ./env.sh` bypasses step 2—it runs the file directly in the parent shell, which is why `source` is required to apply config edits immediately.

---

## Important Concepts

### 1. Local Shell Variable vs. Exported Environment Variable

| Feature | Local Shell Variable (`VAR=val`) | Environment Variable (`export VAR=val`) |
| :--- | :--- | :--- |
| Visible in current shell? | Yes | Yes |
| Passed to child scripts/apps? | No | Yes |
| Listed by `env` or `printenv`? | No | Yes |
| Survives closing terminal? | No | No (unless saved in a config file) |

> **Syntax rule:** Never put spaces around `=` in Bash! `APP=prod` works; `APP = prod` makes Bash try to run a command named `APP`.

### 2. Key Shell Configuration Files

| File | Scope | When It Runs | Important Notes & Distro Differences |
| :--- | :--- | :--- | :--- |
| `/etc/environment` | System-wide (all users) | At login via PAM (`pam_env`) | **Not a shell script.** Plain `KEY=VALUE` only—no `export`, no `$VAR` expansion, no `if` statements. Same on Ubuntu and RHEL. |
| `/etc/profile` | System-wide (all users) | Login shells | Loads `/etc/profile.d/*.sh` scripts. Add custom system-wide scripts in `/etc/profile.d/custom.sh` instead of editing `/etc/profile` directly. |
| `/etc/bash.bashrc` / `/etc/bashrc` | System-wide (Bash) | Interactive shells | **Ubuntu/Debian** uses `/etc/bash.bashrc`. **RHEL/Rocky Linux** uses `/etc/bashrc`. |
| `~/.bash_profile` | Single user | Login shells | Default on **RHEL/Rocky**. Warning: if you create this on Ubuntu, Bash skips `~/.profile` unless you source it manually. |
| `~/.profile` | Single user | Login shells (if `~/.bash_profile` absent) | Default on **Ubuntu/Debian**. Usually sources `~/.bashrc` if running Bash. |
| `~/.bashrc` | Single user | Non-login interactive shells (and login shells when sourced) | Best place for user aliases, prompt settings, and personal `PATH` additions. |

### 3. Persistent vs. Session Variables

- **Session-only:** Run `export AWS_REGION=ap-south-1` in your terminal. Great for quick testing; gone when you disconnect.
- **Persistent (User):** Put `export AWS_REGION=ap-south-1` in `~/.bashrc`, then run `source ~/.bashrc`.
- **Persistent (System-wide):** Put `export JAVA_HOME=/usr/lib/jvm/java-17` in `/etc/profile.d/java.sh` (preferred over editing `/etc/profile`), or put `JAVA_HOME=/usr/lib/jvm/java-17` in `/etc/environment` when non-shell services also need it at login.

---

## Practical Linux Commands

### 1. `printenv` and `env` — Inspect active environment variables

- **Permissions:** Normal user (shows your current shell's exported variables).
- **Difference:** `printenv` prints all or specific environment variables cleanly; `env` can also run a single command with a modified or empty environment (`env -i`).

```bash
printenv PATH HOME USER
```

**Expected output:**
```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
/home/ubuntu
ubuntu
```

**What it means:** Shows the exact directories searched for commands (`PATH`), your home path (`/home/ubuntu`), and your username (`ubuntu`). On RHEL/Rocky AWS EC2 instances, `USER` is typically `ec2-user` and `HOME` is `/home/ec2-user`.

Run a command temporarily with a custom variable (without polluting your shell):

```bash
APP_ENV=staging LOG_LEVEL=debug python3 app.py
```

### 2. `echo` — Print a single variable (or check if a variable is set)

- **Permissions:** Normal user.

```bash
echo "$USER - $HOME"
```

**Expected output:**
```text
ubuntu - /home/ubuntu
```

**What it means:** Double quotes (`"$VAR"`) allow Bash to expand variables while preserving spaces safely. Single quotes (`'$VAR'`) print the literal text `$VAR`.

### 3. `export` and `unset` — Create, promote, and delete variables

- **Permissions:** Normal user (affects current session only).

```bash
export DEPLOY_ENV="production"
export PATH="$PATH:/opt/terraform/bin"
printenv DEPLOY_ENV
```

**Expected output:**
```text
production
```

**What it means:** `DEPLOY_ENV` is now exported to child processes, and `/opt/terraform/bin` is appended to the end of `PATH` for this session.

To remove a variable completely:

```bash
unset DEPLOY_ENV
```

### 4. `which` / `command -v` — Check which binary `PATH` resolves

- **Permissions:** Normal user.

```bash
command -v python3
```

**Expected output:**
```text
/usr/bin/python3
```

**What it means:** Confirms the exact executable found first in `PATH`. `command -v` is POSIX-standard and works reliably in scripts on both Ubuntu/Debian and RHEL/Rocky Linux.

### 5. `source` (or `.`) — Reload shell configuration immediately

- **Permissions:** Normal user (for `~/.bashrc`, `~/.bash_profile`, `~/.profile`). Editing system files under `/etc/` requires `sudo`.

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Expected output:** No output on success (returns exit code `0`).

**What it means:** Appends `~/.local/bin` to the front of `PATH` in `~/.bashrc` and loads it into the **current** terminal immediately.

### 6. System-wide configuration (`/etc/profile.d/` and `/etc/environment`)

- **Permissions:** Requires `sudo` / `root`.
- **Compatibility:** Works identically on **Ubuntu/Debian** and **RHEL/Rocky Linux**.

Create a drop-in script in `/etc/profile.d/` (best practice instead of editing `/etc/profile`):

```bash
sudo tee /etc/profile.d/devops-tools.sh > /dev/null <<'EOF'
export PATH="$PATH:/opt/custom-tools/bin"
export HISTTIMEFORMAT="%F %T "
EOF
sudo chmod 644 /etc/profile.d/devops-tools.sh
```

> **Note:** On **Ubuntu/Debian**, non-login interactive shells do not read `/etc/profile.d/*.sh` unless sourced via a login shell; on **RHEL/Rocky Linux**, `/etc/bashrc` sources `/etc/profile.d/*.sh` for interactive shells too. For variables needed across both login types and graphical/PAM sessions on either distro, add simple `KEY=VALUE` lines to `/etc/environment` with `sudo`.

---

## Real-World DevOps Use Cases

### Scenario 1: Custom Tooling & AWS EC2 User-Data / SSH Provisioning

When launching an AWS EC2 instance (Ubuntu or Amazon Linux / RHEL / Rocky), you often install tools like `kubectl`, `helm`, or custom binaries into `/opt/` or `/usr/local/bin/`, or install Python CLI tools via `pip` into `~/.local/bin`.

- **Problem:** Your Ansible playbook or CI runner connects via SSH (non-interactive shell) and fails with `helm: command not found`, even though `helm` works when you SSH in manually.
- **Solution:** Place binaries in standard directories already in non-interactive `PATH` (`/usr/local/bin`), or configure `/etc/environment` (which PAM loads for SSH sessions) and explicitly set `PATH` inside automation scripts rather than assuming `~/.bashrc` ran.

### Scenario 2: Separating Environments Without Changing Application Code

A Node.js or Python microservice runs behind `systemd` on Linux servers in `staging` and `production`.

- **Problem:** Hardcoding `DB_HOST` or `ENVIRONMENT=prod` in code risks deploying staging configs to production.
- **Solution:** The app reads `os.environ["DB_HOST"]` and `os.environ["ENVIRONMENT"]`. In production, `systemd` loads an environment file (`/etc/myapp/app.env` with `chmod 600`, owned by the service user) via `EnvironmentFile=/etc/myapp/app.env` in the unit file, while sensitive credentials (DB passwords, API tokens) are fetched at runtime from **AWS Secrets Manager** or **AWS Systems Manager (SSM) Parameter Store** using an EC2 **IAM Instance Profile**—no static secrets stored in `~/.bashrc`.

---

## Troubleshooting

### 1. "Command not found" right after installing a tool

- **Why it happens:** The tool was installed to a directory not listed in `PATH` (e.g., `~/.local/bin` or `/usr/local/go/bin`), or you edited `~/.bashrc` without running `source ~/.bashrc`.
- **How to investigate and fix:**
  1. Check your current `PATH`: `echo "$PATH"`
  2. Locate the binary: `find /usr/local /opt ~ -name "<tool_name>" 2>/dev/null`
  3. Add its directory to `PATH` in `~/.bashrc` (or `/etc/profile.d/` for all users) and reload with `source ~/.bashrc`.

### 2. Cron job works manually in terminal, fails in `crontab`

- **Why it happens:** Cron runs in a minimal, non-interactive shell. It does **not** load `~/.bashrc` or `~/.bash_profile`, so `PATH` is minimal (often `/usr/bin:/bin`) and custom env vars are missing.
- **How to investigate and fix:**
  1. Log the cron environment once or use full paths (`/usr/local/bin/aws` instead of `aws`).
  2. Set `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` at the top of the crontab, or source a dedicated env file inside the script.

### 3. Variable works in terminal, missing inside a script or `sudo`

- **Why it happens:**
  - In a script: You forgot `export` (`MY_VAR=1` instead of `export MY_VAR=1`).
  - With `sudo`: `sudo` resets most environment variables (`env_reset`) for security.
- **How to investigate and fix:**
  - Verify with `printenv MY_VAR` (if empty, it was not exported).
  - For `sudo`, avoid blindly passing everything; configure explicit `Defaults env_keep += "HTTP_PROXY HTTPS_PROXY"` in `sudoers` via `sudo visudo` if required.

### 4. Setting `PATH=/my/dir` broke all Linux commands (`ls`, `cat`, `vi` not found)

- **Why it happens:** You overwrote `PATH` instead of appending (`PATH=/my/dir` wiped out `/usr/bin` and `/bin`).
- **How to investigate and fix:**
  1. Run `export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` directly in that shell (`export` is a shell builtin, so it still works even when `PATH` is broken).
  2. Open `~/.bashrc` (`nano ~/.bashrc` or `vi ~/.bashrc`) and fix the typo to `export PATH="$PATH:/my/dir"`.
  3. Always double-check `$PATH` is included when modifying `PATH`!

### 5. `~/.profile` or `~/.bashrc` changes ignored on Ubuntu after creating `~/.bash_profile`

- **Why it happens:** Bash reads `~/.bash_profile` first and ignores `~/.profile` completely if `~/.bash_profile` exists.
- **How to investigate and fix:** Either move your lines into `~/.profile` and remove `~/.bash_profile`, or add `if [ -f ~/.bashrc ]; then . ~/.bashrc; fi` inside `~/.bash_profile`.

---

## Best Practices

1. **Never store production secrets in `.bashrc`, `.bash_profile`, or `/etc/environment`:** Any file world-readable on disk or backed up in dotfiles can leak credentials. On AWS EC2, use **IAM Roles** and **AWS Secrets Manager / SSM Parameter Store**. For `systemd` services, use a `root`- or service-owned file with `chmod 600`.
2. **Never add `.` (current directory) to `PATH`:** Putting `.` in `PATH` (especially at the start) lets an attacker plant a malicious `ls` script in `/tmp` that runs when you inspect the directory.
3. **Never edit `/etc/profile` directly:** Put modular scripts in `/etc/profile.d/name.sh` so OS package updates do not overwrite your changes or cause merge conflicts.
4. **Always quote variables (`"$VAR"`):** Unquoted variables break on spaces and cause unexpected word-splitting or glob expansion in Bash.
5. **Keep `/etc/environment` strictly `KEY=VALUE`:** Do not put `export`, `$PATH`, or shell logic inside `/etc/environment`; PAM does not run a shell to evaluate it.
6. **Always preserve existing `$PATH`:** Write `export PATH="$PATH:/new/dir"` (or `"/new/dir:$PATH"`), never `export PATH="/new/dir"`.
7. **Avoid `chmod 777` or exposing env dumps in logs:** Never print all `env` output into CI/CD logs or public debug endpoints—it often exposes tokens and keys.

---

## Interview Preparation

**Q1. What is the difference between a local shell variable and an environment variable?**
- **Answer:** A local shell variable (`PORT=8080`) exists only inside the current shell session. An environment variable (`export PORT=8080`) is marked for inheritance so any child process spawned from that shell receives a copy of it.

**Q2. What is the difference between `~/.bash_profile` and `~/.bashrc`?**
- **Answer:** `~/.bash_profile` runs once for **login shells** (like SSH logins or `su -`), while `~/.bashrc` runs for **non-login interactive shells** (like opening a new terminal tab or running `bash`). On RHEL/Rocky Linux, `~/.bash_profile` sources `~/.bashrc` by default. On Ubuntu/Debian, `~/.profile` is used by default and sources `~/.bashrc`—creating `~/.bash_profile` on Ubuntu causes Bash to skip `~/.profile`.

**Q3. What does `source ~/.bashrc` do, and why can't you just run `./my_env.sh` to set variables in your current terminal?**
- **Answer:** Running `./my_env.sh` starts a child subshell, sets variables inside that child, and destroys them when the child exits. `source ~/.bashrc` (or `. ~/.bashrc`) executes the file inside the **current** shell process, so variable and `PATH` updates persist in your active session.

**Q4. (Real-World Scenario) A developer says: "My Python backup script works fine when I run it over SSH, but fails at 2:00 AM in `crontab` with `aws: command not found` and missing `APP_ENV`." What is happening and how do you fix it?**
- **Answer:** Interactive SSH sessions load login/shell configs (`/etc/profile`, `~/.bashrc`) which set `PATH` (including `/usr/local/bin`) and exported variables. Cron runs in a minimal non-interactive shell that skips `~/.bashrc` and `~/.bash_profile`. To fix it safely: use absolute paths in the script (e.g., `/usr/local/bin/aws`), define `PATH` explicitly in the crontab or script, and load non-secret config from a dedicated `env` file (with secrets fetched from AWS Secrets Manager/SSM via IAM role).

**Q5. (Real-World Scenario) You added `export PATH=$PATH:/opt/java/bin` inside `/etc/environment` on an Ubuntu server, rebooted, and now `/opt/java/bin` isn't working—in fact `PATH` literally contains the text `$PATH`. Why?**
- **Answer:** `/etc/environment` is parsed by PAM (`pam_env`), not by Bash. It does not support `export` statements or variable expansion like `$PATH`. The fix is to remove `export` and write the full literal `PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/java/bin"` in `/etc/environment`, or better yet, put `export PATH="$PATH:/opt/java/bin"` inside a shell script at `/etc/profile.d/java.sh`.

---

## Quick Revision

### Key Takeaways

- Environment variables (`export VAR=value`) are inherited by child processes; child changes never flow back to the parent shell.
- `PATH` controls where commands are found; always include `$PATH` when updating it.
- Login shells read `/etc/profile` (+ `/etc/profile.d/*.sh`) and `~/.bash_profile` (or `~/.profile`); interactive non-login shells read `~/.bashrc`.
- `/etc/environment` is plain `KEY=VALUE` only (no `export`, no `$VAR`).
- Non-interactive shells (cron, `systemd`) do **not** read `~/.bashrc`—configure paths and `EnvironmentFile` explicitly.

### Commands Cheat Sheet

| Command | Purpose | Permission |
| :--- | :--- | :--- |
| `printenv` / `env` | List exported environment variables | Normal user |
| `printenv VAR` / `echo "$VAR"` | Check value of one variable | Normal user |
| `export VAR="value"` | Set an env var for the current session & children | Normal user |
| `unset VAR` | Remove a variable from the current shell | Normal user |
| `command -v tool` | Show which executable `PATH` resolves | Normal user |
| `source ~/.bashrc` | Apply config changes to the current shell immediately | Normal user |
| `sudo visudo` | Safely configure `env_keep` for `sudo` | `sudo` / `root` |
| `/etc/profile.d/custom.sh` | Best place for system-wide shell env vars | `sudo` / `root` |

### What to Remember for Actual DevOps Work

- On **AWS EC2**, never store static AWS access keys in `~/.bashrc` or `/etc/environment`—attach an **IAM Role** and pull secrets from SSM/Secrets Manager.
- When debugging "command not found" or missing variables in **Docker, cron, systemd, or CI/CD**, check **which shell type** is running and **which user** owns the process before assuming `~/.bashrc` was loaded.
