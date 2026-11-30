# File Permissions and Ownership
> Control who can read, modify, execute, and own files and directories on Linux and AWS EC2.

---

## 1. Introduction

- In Linux, **every file and directory** has an **owner** (user), a **group**, and **permission bits** (`r`, `w`, `x`).
- Access is split across three audiences: **Owner (`u`)**, **Group (`g`)**, and **Others (`o`)**.
- Each audience gets three permissions: **Read (`r` = 4)**, **Write (`w` = 2)**, and **Execute (`x` = 1)**.
- **Special permissions** (`SUID`, `SGID`, **Sticky Bit**) and **`umask`** control elevated execution, shared folders, and default permissions for new files.

**Real-world analogy:** Think of a hotel room—the **owner** is the guest with the master key, the **group** is housekeeping with access to clean, **others** are strangers in the hallway, and permissions decide who can look inside (`r`), rearrange items (`w`), or enter the room (`x`).

---

## 2. Why Is It Needed?

- **Protects secrets on EC2:** Prevents local users or compromised services from reading `.env` files, database passwords, or SSH private keys (`.pem`).
- **Enforces least privilege:** Web servers like Nginx (`nginx` / `www-data`) only need read access to web assets, not write access to system configs.
- **Enables safe team collaboration:** Multiple DevOps engineers or CI/CD runners can share deployment folders using group ownership (`SGID`) without using `root`.
- **Prevents SSH lockouts & pipeline failures:** SSH refuses private keys with loose permissions, and `Permission denied` is one of the top causes of broken deployments.

---

## 3. How It Works

1. **Identity check order:** When a process accesses a file, the kernel checks **Owner (`u`) → Group (`g`) → Others (`o`)** in strict order and stops at the first match (`root` bypasses standard `rwx` checks).
2. **Directory traversal:** To reach `/var/www/app/index.html`, a user needs execute (`x`) permission on every parent directory (`/`, `/var`, `/var/www`, `/var/www/app`).
3. **File vs. Directory meaning:**
   - On a **file**: `r` = read content, `w` = edit content, `x` = run as program/script.
   - On a **directory**: `r` = list names (`ls`), `w` = create/delete/rename files inside, `x` = enter (`cd`) and access metadata.
4. **Numeric (octal) math & `umask`:** Permissions add up (`r=4`, `w=2`, `x=1`; e.g., `rwx = 7`, `r-x = 5`, `r-- = 4`). New files start at `666` (dirs `777`) minus **`umask`** (commonly `0002` or `0022`).
5. **Special permission bits (4th leading digit):**
   - **`SUID` (`4` / `u+s`):** Runs an executable as the file owner (e.g., `/usr/bin/passwd`).
   - **`SGID` (`2` / `g+s`):** New files in a directory inherit the directory's group.
   - **Sticky Bit (`1` / `+t`):** Only the file owner (or `root`) can delete files inside a shared directory (e.g., `/tmp`).

```text
-rwxr-xr-- 1 ec2-user devops 1024 Dec 01 10:00 deploy.sh
│└┬┘└┬┘└┬┘   └───┬──┘ └──┬─┘
│ │  │  │        │       └── Group owner (devops)
│ │  │  │        └────────── User owner (ec2-user)
│ │  │  └─────────────────── Others: r-- (4)
│ │  └────────────────────── Group:  r-x (5)
│ └───────────────────────── Owner:  rwx (7) -> chmod 754
└─────────────────────────── Type: - (file), d (dir), l (symlink)
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `ls -l` | View file type, permissions, owner, and group | No |
| `chmod` | Change file or directory permissions (`rwx`, `SUID`, `SGID`, sticky) | Only if you are not the owner |
| `chown` | Change user owner and/or group owner | Yes (to change user owner) |
| `chgrp` | Change group owner of a file or directory | Only if not owner / not in target group |
| `umask` | View or set default permission mask for new files/dirs | No |
| `stat` | Show detailed octal permissions, UID/GID, and timestamps | No |

### Viewing Permissions (`ls -l`, `stat`)

```bash
# Inspect permissions and ownership of files in the current directory
ls -ld /tmp deploy.sh
```
Expected output:
```text
drwxrwxrwt. 10 root     root     240 Dec  1 10:00 /tmp
-rw-r--r--.  1 ec2-user ec2-user 120 Dec  1 10:05 deploy.sh
```
*(Note: On `/tmp`, the trailing `t` indicates the Sticky Bit. On Ubuntu, the user/group shown for your home files is `ubuntu ubuntu` instead of `ec2-user ec2-user`.)*

### Changing Permissions (`chmod`)

```bash
# Symbolic mode: add execute permission for the owner only
chmod u+x deploy.sh

# Numeric mode: owner=rwx(7), group=rx(5), others=none(0)
chmod 750 deploy.sh

# Set SGID (2) on a shared directory so new files inherit its group
chmod 2770 /srv/shared-app
```
Expected output:
```text
(no output on success; verify with ls -l)
```

| Flag / Mode | Meaning |
|-------------|---------|
| `-R` | Apply changes recursively to a directory and all contents (use carefully!) |
| `u` / `g` / `o` / `a` | Target User (owner), Group, Others, or All |
| `+` / `-` / `=` | Add, remove, or set exact permissions |
| `400` / `600` | Read-only (`400`) or read/write (`600`) for owner only—standard for SSH keys and `.env` secrets |

### Changing Ownership (`chown`, `chgrp`)

```bash
# Change both owner and group recursively on a web folder (Amazon Linux 2023 Nginx)
sudo chown -R nginx:nginx /var/www/myapp

# Ubuntu difference: Nginx/Apache run as www-data instead of nginx
sudo chown -R www-data:www-data /var/www/myapp

# Change only the group owner
sudo chgrp devops /srv/shared-app
```
Expected output:
```text
(no output on success; use -v to print changes)
```

| Option | Meaning |
|--------|---------|
| `user:group` | Set both user and group (`user:` sets user and that user's primary group; `:group` sets group only) |
| `-R` | Recursive ownership change across directories and files |
| `-v` | Verbose—prints each file whose ownership changed |

### Default Mask (`umask`)

```bash
# Check current default umask
umask

# Set stricter umask for the current shell (new files 600, new dirs 700)
umask 0077
```
Expected output:
```text
0002
```
*(Note: Both Amazon Linux 2023 and Ubuntu typically default to `0002` for regular login users and `0022` for `root`.)*

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Secure a Secrets File and Make a Script Executable
1. Create a practice directory, a mock `.env` file, and a script:
   ```bash
   mkdir ~/perm-lab && cd ~/perm-lab
   echo "DB_PASS=demo_only_value" > app.env
   printf '#!/bin/bash\necho "Deploy script running as: $(whoami)"\n' > deploy.sh
   ls -l
   ```
   Expected output:
   ```text
   total 8
   -rw-rw-r--. 1 ec2-user ec2-user 25 Dec  1 10:10 app.env
   -rw-rw-r--. 1 ec2-user ec2-user 56 Dec  1 10:10 deploy.sh
   ```
   **What this teaches:** New files are created without `x` permission due to `umask` (`666 - 002 = 664`).

2. Try running the script, then fix its permissions and lock down `app.env`:
   ```bash
   ./deploy.sh
   ```
   Expected output:
   ```text
   -bash: ./deploy.sh: Permission denied
   ```
   Now apply `chmod`:
   ```bash
   chmod 750 deploy.sh
   chmod 600 app.env
   ./deploy.sh
   ls -l
   ```
   Expected output:
   ```text
   Deploy script running as: ec2-user
   total 8
   -rw-------. 1 ec2-user ec2-user 25 Dec  1 10:10 app.env
   -rwxr-x---. 1 ec2-user ec2-user 56 Dec  1 10:10 deploy.sh
   ```
   **What this teaches:** `600` restricts secrets to the owner only; `750` lets the owner run the script and the group read/run it.

### Exercise 2: Test Directory Ownership and Group Inheritance (`SGID`)
1. Create a shared directory and assign group ownership to `adm` (exists on both Amazon Linux 2023 and Ubuntu) with `SGID`:
   ```bash
   sudo mkdir -p /tmp/devops-shared
   sudo chgrp adm /tmp/devops-shared
   sudo chmod 2775 /tmp/devops-shared
   ls -ld /tmp/devops-shared
   ```
   Expected output:
   ```text
   drwxrwsr-x. 2 root adm 40 Dec  1 10:15 /tmp/devops-shared
   ```
   **What this teaches:** The `s` in `rws` shows `SGID` is active on the directory.

2. Create a file inside and verify its group automatically becomes `adm`:
   ```bash
   sudo touch /tmp/devops-shared/release.txt
   ls -l /tmp/devops-shared/release.txt
   ```
   Expected output:
   ```text
   -rw-r--r--. 1 root adm 0 Dec  1 10:16 /tmp/devops-shared/release.txt
   ```
   **What this teaches:** With `SGID`, new files inherit the parent directory's group instead of the creator's primary group.

### Exercise 3: Observe `umask` and Sticky Bit Behavior
1. Check `umask` and `/tmp` permissions:
   ```bash
   umask
   ls -ld /tmp
   ```
   Expected output:
   ```text
   0002
   drwxrwxrwt. 10 root root 260 Dec  1 10:16 /tmp
   ```
   **What this teaches:** `0002` keeps group write enabled (`rw-rw-r--`), while `/tmp` uses the Sticky Bit (`t`) so users cannot delete each other's temp files.

### Exercise 4: Cleanup (Avoid Unwanted Files & AWS Charges)
1. Remove the practice files on EC2:
   ```bash
   rm -rf ~/perm-lab
   sudo rm -rf /tmp/devops-shared
   ```
   *(Warning: Double-check paths before running `rm -rf` with `sudo`.)*
2. Exit SSH (`exit`) and **stop or terminate** your practice EC2 instance in the AWS Console if you launched it only for this lab to avoid ongoing charges.

---

## 6. Real-World DevOps Usage

- **SSH & Cloud Keys:** AWS requires `.pem` private keys and `~/.ssh/authorized_keys` to use strict permissions (`400` or `600`); SSH rejects logins if keys are readable by group or others.
- **Nginx / Web Servers:** Production web roots (`/var/www/html`) are owned by `nginx` (Amazon Linux 2023) or `www-data` (Ubuntu) with `755` on directories and `644` on static files so the server can read files without letting anonymous processes write to them.
- **CI/CD Pipelines (Jenkins / GitHub Runners):** Deployment agents often share build artifacts via a `devops` group with `SGID` (`2775`) so Jenkins and application services can read the same release directory without running as `root`.
- **Docker & Ansible:** Container bind mounts fail with `Permission denied` when host directory UID/GID mismatches the container user, and Ansible playbooks explicitly set `mode: '0600'` and `owner:` on templated secrets and configs.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | `.pem` or `~/.ssh/id_rsa` is readable by group/others | Run `chmod 400 your-key.pem` (on Windows PowerShell, remove inherited permissions via `icacls`) |
| `bash: ./script.sh: Permission denied` | File lacks execute (`x`) permission | Run `chmod u+x script.sh` (or `chmod 750 script.sh`) |
| `chown: changing ownership of ... Operation not permitted` | Regular users cannot transfer file ownership to another user | Prefix the command with `sudo chown ...` |
| Nginx returns `403 Forbidden` | Web user (`nginx` / `www-data`) lacks `x` on a parent directory or `r` on files | Ensure parent dirs have `755` (`+x`), files have `644` (`+r`), and correct owner via `chown` |
| Cannot delete a file in a shared dir even with `w` on the file | Missing `w`/`x` on parent dir, OR Sticky Bit (`t`) is set and you don't own the file | Check parent dir permissions (`ls -ld dir/`); only file owner or `root` can delete in sticky dirs |

---

## 8. Interview Questions

**Beginner:**
1. Q: What does `chmod 754 app.sh` mean?
   A: Owner gets `rwx` (`7`), Group gets `r-x` (`5`), and Others get `r--` (`4`).

2. Q: What is the difference between `x` on a file and `x` on a directory?
   A: On a file, `x` lets you execute it as a program/script; on a directory, `x` lets you `cd` into it and access files inside.

3. Q: What does `umask 022` do?
   A: It subtracts `022` from default permissions (`666` for files, `777` for directories), creating new files as `644` (`rw-r--r--`) and directories as `755` (`rwxr-xr-x`).

**Intermediate:**
4. Q: On an EC2 server, a user owns `report.log` with permissions `----rwxrwx` (`077`). Can the owner read `report.log`?
   A: No. Linux evaluates permissions in **Owner → Group → Others** order and stops at the first match; because the owner bits are `---`, access is denied even though group and others have `rwx`.

5. Q: How do you ensure every new file created inside `/opt/releases` automatically belongs to the `deploy` group?
   A: Set the group to `deploy` (`sudo chgrp deploy /opt/releases`) and enable `SGID` on the directory (`sudo chmod g+s /opt/releases` or `chmod 2775`).

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `r`, `w`, `x` values | `r = 4`, `w = 2`, `x = 1` (sum per class: `u`, `g`, `o`) |
| Evaluation order | `root` bypasses `rwx`; otherwise kernel checks `u` → `g` → `o` (first match wins) |
| `chmod` | Changes permissions (`600` for secrets, `750`/`755` for scripts/dirs) |
| `chown` / `chgrp` | Changes owner and/or group (`nginx` on AL2023, `www-data` on Ubuntu) |
| `umask` | Default mask subtracted from `666` (files) and `777` (dirs) |
| `SUID` / `SGID` / Sticky | `4` (run as owner), `2` (inherit group), `1` (owner-only delete in shared dir) |

**Must-remember commands:**
```bash
ls -la                       # Inspect permissions, owner, and group
chmod 400 key.pem            # Lock down SSH private key (read-only for owner)
chmod 750 deploy.sh          # Allow owner rwx and group rx on a script
sudo chown -R user:group dir # Recursively set owner and group on a folder
umask                        # Show default permission mask for new files
```

---
*Topic 04 of 20 | Linux Fundamentals for DevOps*
