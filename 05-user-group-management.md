# User and Group Management
> Control who can access your Linux server, what files they can touch, and which admin commands they can run.

---

## 1. Introduction
- **Users** are individual accounts (human engineers or background services) tracked by a unique **UID** (User ID).
- **Groups** are collections of users tracked by a **GID** (Group ID) to share file and command permissions easily.
- **Root (`UID 0`)** is the superuser with unrestricted control; regular users rely on `sudo` for temporary admin privileges.
- **System files** (`/etc/passwd`, `/etc/shadow`, `/etc/group`) store account details, password hashes, and group memberships.

**Real-world analogy:** Think of an office building — each employee gets a personal ID badge (user), belongs to a department like Engineering or Finance (group), and only security-cleared staff get a temporary master key (`sudo`) for restricted rooms.

---

## 2. Why Is It Needed?
- **Principle of Least Privilege:** Running everything as `root` means one typo or compromised app can wipe the entire EC2 instance.
- **Accountability & Auditing:** Giving each DevOps engineer a separate user account lets `/var/log/auth.log` or `/var/log/secure` track who ran which `sudo` command.
- **Service Isolation:** Apps like Nginx, Docker, and Jenkins run under dedicated non-login system users so a breach in one service cannot access another.
- **Team Access Management:** Adding or removing a user from a group updates permissions across shared directories without changing every file individually.

---

## 3. How It Works
1. When you run `useradd` or `groupadd`, Linux assigns a **UID** and **GID** (standard human users usually start at `1000` on Ubuntu and Amazon Linux 2023).
2. Account metadata (username, UID, GID, home directory, login shell) is written to `/etc/passwd`, while the password hash goes into `/etc/shadow`.
3. When a user logs in or runs `sudo`, Linux verifies their identity against `/etc/shadow` (or SSH keys) and checks `/etc/sudoers` and `/etc/sudoers.d/` for admin rules.

```
[ User runs: sudo systemctl restart nginx ]
                  │
                  ▼
      Checks /etc/passwd & /etc/group (UID/GID & group membership)
                  │
                  ▼
      Checks /etc/sudoers & /etc/sudoers.d/* (Is user/group allowed?)
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   [Allowed]            [Denied]
Runs as root (UID 0)   Logs incident & blocks command
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `whoami` / `id` | Shows current username, UID, GID, and groups | No |
| `useradd` | Creates a new user account | Yes |
| `passwd` | Sets, updates, or locks a user password | Yes (for other users) |
| `usermod` | Modifies an existing user (groups, shell, lock) | Yes |
| `userdel` | Deletes a user account | Yes |
| `groupadd` | Creates a new group | Yes |
| `sudo` | Runs a single command with `root` privileges | No (requires sudoers permission) |
| `visudo` | Safely edits `/etc/sudoers` with syntax checking | Yes |

### Inspecting Users and Account Files
```bash
# Check current user identity, UID, GID, and group memberships
id

# View your user entry in /etc/passwd
grep "^$USER:" /etc/passwd

# View your encrypted password status in /etc/shadow (requires sudo)
sudo grep "^$USER:" /etc/shadow
```
Expected output:
```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal)
ec2-user:x:1000:1000:EC2 Default User:/home/ec2-user:/bin/bash
ec2-user:!!:19800:0:99999:7:::
```
- `/etc/passwd` format: `username:x:UID:GID:comment:home_dir:login_shell` (`x` means the password hash is stored in `/etc/shadow`).
- `/etc/shadow` `!!` or `*` means password login is locked/disabled (normal on EC2, which uses SSH keys).

### Creating Users and Groups
```bash
# Create a new group
sudo groupadd devops

# Create a user with a home directory (-m) and bash shell (-s)
sudo useradd -m -s /bin/bash deploy

# Set a password for the new user (optional on key-only EC2)
sudo passwd deploy
```
Expected output:
```text
Changing password for user deploy.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```
- **Key flags:** `-m` creates `/home/<user>`; `-s /bin/bash` sets the default shell; `-r` creates a system account (no home dir, UID < 1000).
- **OS Difference:** On Ubuntu, `useradd` does **not** create a home directory unless you pass `-m` (Ubuntu also has an interactive `adduser` wrapper). Amazon Linux 2023 uses `useradd` directly (`adduser` is a symlink to `useradd`). Always use `useradd -m -s /bin/bash` for consistency on both.

### Modifying Users and Sudo Access
```bash
# Add user to a supplementary group (-a = append, -G = supplementary group)
sudo usermod -aG devops deploy

# Verify group membership
id deploy

# Safely edit sudoers configuration (never edit /etc/sudoers directly)
sudo visudo
```
Expected output:
```text
uid=1001(deploy) gid=1001(deploy) groups=1001(deploy),1002(devops)
```
- **Critical rule:** Always use `-aG` together. Running `usermod -G devops deploy` without `-a` **removes** the user from all other supplementary groups.
- **OS Difference:** The default admin sudo group is **`wheel`** on Amazon Linux 2023 and **`sudo`** on Ubuntu.
- **Best practice:** Put custom sudo rules in `/etc/sudoers.d/<filename>` instead of editing `/etc/sudoers` directly, and always validate with `sudo visudo -cf /etc/sudoers.d/<filename>`.

### Locking and Deleting Users
```bash
# Lock a user account without deleting their files
sudo usermod -L deploy

# ⚠️ Warning: Permanently delete user AND their home directory (-r)
sudo userdel -r deploy
```
Expected output:
```text
(No output on success; exit code 0)
```
- **Warning:** `sudo userdel -r <user>` permanently deletes `/home/<user>` and all files inside it. Lock accounts first (`usermod -L`) if you may need their data later.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Inspect Default EC2 User and Auth Files
1. Check your current user, groups, and how EC2 grants passwordless `sudo`:
```bash
id
ls -l /etc/passwd /etc/shadow
sudo cat /etc/sudoers.d/90-cloud-init-users
```
Expected output (Amazon Linux 2023 example; Ubuntu shows `ubuntu` and group `sudo`):
```text
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal)
-rw-r--r--. 1 root root 1412 Mar 10 00:00 /etc/passwd
----------. 1 root root  745 Mar 10 00:00 /etc/shadow
ec2-user ALL=(ALL) NOPASSWD:ALL
```
- **What this teaches:** `/etc/passwd` is readable by everyone, `/etc/shadow` is locked down to `root`, and AWS cloud-init configures passwordless `sudo` via `/etc/sudoers.d/90-cloud-init-users`.

### Exercise 2: Create a Team Group and Deploy User
1. Create a `devops` group and a `deploy` user, then add `deploy` to `devops`:
```bash
sudo groupadd devops
sudo useradd -m -s /bin/bash deploy
sudo usermod -aG devops deploy
id deploy
```
Expected output:
```text
uid=1001(deploy) gid=1001(deploy) groups=1001(deploy),1002(devops)
```
- **What this teaches:** How to provision a non-root user and assign them to a team group using portable flags that work on both Amazon Linux 2023 and Ubuntu.

### Exercise 3: Grant Limited Sudo Access Safely
1. Allow the `deploy` user to restart `nginx` (or check `systemctl status`) without full `root` access by creating a drop-in sudoers file:
```bash
echo "deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl status *" | sudo tee /etc/sudoers.d/deploy-ops
sudo chmod 0440 /etc/sudoers.d/deploy-ops
sudo visudo -cf /etc/sudoers.d/deploy-ops
```
Expected output:
```text
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl status *
/etc/sudoers.d/deploy-ops: parsed OK
```
2. Test the rule by switching to `deploy` and running an allowed vs. disallowed command:
```bash
sudo su - deploy -c "sudo systemctl status sshd --no-pager | head -n 3"
sudo su - deploy -c "sudo cat /etc/shadow"
```
Expected output:
```text
● sshd.service - OpenSSH Daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; preset: enabled)
     Active: active (running) ...

Sorry, user deploy is not allowed to execute '/bin/cat /etc/shadow' as root on ip-172-31-x-x.
```
- **What this teaches:** How to enforce least privilege with `/etc/sudoers.d/` and verify syntax with `visudo -cf` so you never break `sudo` access on your server.

### Exercise 4: Clean Up Test Resources
1. Remove the test sudoers file, user, home directory, and group:
```bash
sudo rm -f /etc/sudoers.d/deploy-ops
sudo userdel -r deploy
sudo groupdel devops
```
2. Exit your EC2 session and stop/terminate the instance in the AWS Console if you are done practicing (to avoid AWS charges).
- **What this teaches:** Clean offboarding of users and sudo rules keeps servers secure and free of orphaned accounts.

---

## 6. Real-World DevOps Usage
- **CI/CD Deployment Users (Jenkins / GitHub Actions):** Create a dedicated `deploy` user with SSH key access and restricted `sudo` rules only for restarting `nginx` or `systemctl reload` services.
- **Docker Group Access:** Engineers or automation runners are added to the `docker` group (`sudo usermod -aG docker <user>`) so they can run containers without full `root` access (note: `docker` group effectively grants root-equivalent power, so restrict it to trusted users).
- **Service Accounts for Apps:** Installing Nginx, PostgreSQL, or Jenkins automatically creates system users (`nginx`/`www-data`, `postgres`, `jenkins`) with `/sbin/nologin` or `/bin/false` shells so nobody can SSH in as them.
- **Configuration Management (Ansible):** Teams automate user onboarding and offboarding across dozens of EC2 instances using Ansible's `user` and `group` modules instead of running `useradd` manually.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `<user> is not in the sudoers file. This incident will be reported.` | User is not in `wheel` (AL2023) / `sudo` (Ubuntu) or `/etc/sudoers.d/` | Run `sudo usermod -aG wheel <user>` (AL2023) or `sudo usermod -aG sudo <user>` (Ubuntu) from an admin session |
| `Permission denied` when running `cat /etc/shadow` | `/etc/shadow` stores password hashes and is restricted to `root` | Prefix with `sudo`, e.g., `sudo grep "^user:" /etc/shadow` |
| User lost `wheel`/`sudo` access after running `usermod -G` | Forgot `-a` (append), so `-G` overwrote existing supplementary groups | Re-add all required groups using `-aG`: `sudo usermod -aG wheel,devops <user>` |
| `sudo: parse error in /etc/sudoers` | `/etc/sudoers` or `/etc/sudoers.d/*` was edited manually with invalid syntax | Always use `sudo visudo` or validate drop-in files with `sudo visudo -cf /etc/sudoers.d/<file>` |
| `userdel: user <name> is currently used by process <PID>` | User still has active SSH sessions or background processes | End their processes first (`sudo pkill -u <name>`), then run `sudo userdel -r <name>` |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `/etc/passwd` and `/etc/shadow`?
   A: `/etc/passwd` is world-readable and stores user account metadata (username, UID, GID, home directory, shell), while `/etc/shadow` is restricted to `root` and stores encrypted password hashes and password expiration settings.

2. Q: Why should you use `visudo` instead of editing `/etc/sudoers` directly with `nano` or `vim`?
   A: `visudo` validates syntax before saving and prevents file corruption from simultaneous edits, avoiding a broken `sudo` setup that could lock you out of admin access.

3. Q: What does the `-a` flag do in `usermod -aG docker ec2-user`?
   A: `-a` (append) adds the user to the `docker` group while keeping their existing supplementary groups; omitting `-a` replaces all existing supplementary groups.

**Intermediate:**
4. Q: A junior engineer created an admin user `alice` in the `wheel` group on Amazon Linux 2023, then ran `sudo usermod -G developers alice` and locked `alice` out of `sudo`. Why did this happen and how do you fix it?
   A: Omitting `-a` replaced `alice`'s supplementary groups with only `developers`, removing her from `wheel`. Log in as `ec2-user` (or another admin) and run `sudo usermod -aG wheel alice` (use `sudo` instead of `wheel` on Ubuntu).

5. Q: How do you grant a deployment user permission to restart only Nginx via `sudo` without giving full `root` privileges?
   A: Create a drop-in file in `/etc/sudoers.d/` (with `0440` permissions and validated via `visudo -cf`) containing: `deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx`.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `/etc/passwd` | World-readable user database (`user:x:UID:GID:info:home:shell`) |
| `/etc/shadow` | Restricted file holding password hashes and aging/lock rules |
| `wheel` vs `sudo` | Default admin group on Amazon Linux 2023 (`wheel`) vs Ubuntu (`sudo`) |
| `usermod -aG` | Always pair `-a` with `-G` to append groups without wiping existing ones |
| `visudo` & `/etc/sudoers.d/` | Safe syntax-checked way to manage least-privilege `sudo` rules |

**Must-remember commands:**
```bash
id                                    # Show UID, GID, and all group memberships
sudo useradd -m -s /bin/bash <user>   # Create user with home dir and bash shell
sudo usermod -aG <group> <user>       # Append user to a supplementary group
sudo passwd <user>                    # Set or change a user's password
sudo visudo -cf /etc/sudoers.d/<file> # Validate a custom sudoers drop-in file
```

---
*Topic 05 of 20 | Linux Fundamentals for DevOps*
