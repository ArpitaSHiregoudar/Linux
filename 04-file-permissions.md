# Linux File Permissions and Ownership: Controlling Who Can Read, Edit, and Run Everything

File permissions and ownership decide exactly which users and services can view, modify, execute, or delete every file and directory on a Linux system.

---

## What is it?

Imagine a shared office building with keycards. Every room has a **door owner** (the person responsible for it), a **department** (a team that works there), and **visitors** (everyone else in the building). Even if you are allowed inside the building, your keycard decides whether you can **look inside** a room, **rearrange the furniture**, or **use the equipment**.

In Linux, **everything is treated like a file**—text files, scripts, directories, and even hardware devices. To keep multi-user systems organized and secure, every file and directory carries two pieces of security metadata:

1. **Ownership**:
   - **User (Owner / `u`)**: Usually the user account that created the file.
   - **Group (`g`)**: A named collection of users (such as `devops` or `www-data`) who share common access.
   - **Others (`o`)**: Every other user account on the system who is neither the owner nor in the assigned group.
2. **Permissions (`rwx`)**:
   - **Read (`r`)**: View contents.
   - **Write (`w`)**: Modify contents.
   - **Execute (`x`)**: Run a program/script or enter a directory.

When a single owner and single group are not enough, Linux also provides **umask** (default permission rules for newly created files), **special permissions** (`SUID`, `SGID`, and the **sticky bit**), and **ACLs** (Access Control Lists for granting per-user or per-group rules beyond the basic three).

---

## Why is it needed?

Linux servers rarely run just one person's work. A single production EC2 instance or VM might run Nginx, a Python/Node.js app, a database, monitoring agents, and SSH sessions for several engineers at the same time.

Without strict permissions and ownership:

- **Accidental damage**: A junior engineer or buggy script could delete `/etc/passwd` or overwrite production configs.
- **Credential leaks**: Any local user or compromised web process could read SSH private keys (`~/.ssh/id_rsa`), `.env` files, or AWS credentials.
- **Lateral movement during an attack**: If a web server is exploited, proper isolation ensures the attacker (running as a low-privilege service user like `www-data` or `nginx`) cannot modify system binaries or read other apps' secrets.
- **Broken deployments and services**: In DevOps, `Permission denied` errors are one of the top causes of failed CI/CD pipelines, SSH login rejections, and crashing services.

---

## How does it work?

Whenever a user or process tries to access a file or directory, the Linux kernel evaluates permissions in a **top-down, first-match order**—it does not combine User, Group, and Others together.

```mermaid
flowchart TD
    A["Process requests access (r, w, or x) to a file"] --> B{"Is the process running as root (UID 0)?"}
    B -- Yes --> C["Access granted (root bypasses standard rwx checks)"]
    B -- No --> D{"Is process UID == file Owner?"}
    D -- Yes --> E["Check Owner (u) permission bits only"]
    D -- No --> F{"Is process in the file's Group (or named ACL)?"}
    F -- Yes --> G["Check Group (g) / matching ACL entry"]
    F -- No --> H["Check Others (o) permission bits"]
    E --> I{"Requested bit allowed?"}
    G --> I
    H --> I
    I -- Yes --> J["Access Allowed"]
    I -- No --> K["Error: Permission denied"]
```

### Step-by-step evaluation

1. **Path traversal check**: Before reaching a file, the process must have **execute (`x`)** permission on every parent directory in the path (for example, `/`, `/var`, `/var/www`, `/var/www/app`).
2. **Root check**: If the process runs as `root` (UID `0`), standard `rwx` checks are bypassed (though an executable file still needs at least one `x` bit set to run).
3. **Identity match**: The kernel checks in strict order: **Owner (`u`) -> Group (`g`) -> Others (`o`)**.
   - **Important nuance**: If you own a file and your owner bits are `---` (no access), you are **denied** even if the group or others bits allow `rwx`. The kernel stops at the first matching category.
4. **ACL check (if configured)**: If an extended ACL exists (marked by a `+` in `ls -l`), the kernel checks named user and named group entries, bounded by the ACL **mask**.

---

## Important Concepts

### 1. Reading `ls -l` Output

```text
-rwxr-xr-- 1 alice devops 2048 Nov 26 10:15 deploy.sh
│└┬┘└┬┘└┬┘   └──┬─┘ └──┬─┘
│ │  │  │       │      └── Group owner (devops)
│ │  │  │       └───────── User owner (alice)
│ │  │  └───────────────── Others permissions (r--)
│ │  └──────────────────── Group permissions (r-x)
│ └─────────────────────── Owner permissions (rwx)
└───────────────────────── File type (- = file, d = directory, l = symlink)
```

### 2. Files vs. Directories (`r`, `w`, `x` behave differently!)

Beginners often assume `r`, `w`, and `x` mean the same thing everywhere. They do not:

| Permission | On a Regular File | On a Directory |
| :--- | :--- | :--- |
| **`r` (Read)** | Read file contents (`cat`, `less`) | List filenames inside (`ls`) |
| **`w` (Write)** | Modify or truncate file contents | Create, rename, or delete files inside (requires `x` too) |
| **`x` (Execute)** | Run as a script or binary program | Enter/traverse directory (`cd`) and read file metadata |

> **Key takeaway**: Deleting a file depends on **write + execute (`wx`) permission on the parent directory**, not on write permission on the file itself.

### 3. Numeric (Octal) vs. Symbolic Notation

Each permission bit has a numeric power-of-two weight:

- **`r` = 4**
- **`w` = 2**
- **`x` = 1**
- **`-` = 0**

Add the numbers for each triad (User, Group, Others):

| Octal | Binary | Symbolic | Typical Meaning |
| :--- | :--- | :--- | :--- |
| `7` | `111` | `rwx` | Full access (read, write, execute) |
| `6` | `110` | `rw-` | Read and write (standard for data/config files) |
| `5` | `101` | `r-x` | Read and execute (standard for shared scripts/dirs) |
| `4` | `100` | `r--` | Read-only |
| `0` | `000` | `---` | No access |

Common production presets:

- **`600` (`rw-------`)**: Private SSH keys, `.env` secrets, SSL private keys.
- **`640` (`rw-r-----`)**: App configs readable by owner and service group, hidden from everyone else.
- **`644` (`rw-r--r--`)**: Publicly readable static files (HTML, CSS, `/etc/hosts`).
- **`755` (`rwxr-xr-x`)**: Standard directories and executable scripts.
- **`700` (`rwx------`)**: Private directories (such as `~/.ssh`).

Symbolic notation uses targets (`u` user, `g` group, `o` others, `a` all), operators (`+` add, `-` remove, `=` set exact), and bits (`r`, `w`, `x`, `X`).

- Tip: Uppercase **`X`** adds execute permission **only** to directories or files that already have at least one execute bit—ideal for recursive fixes (`chmod -R a+rX dir/`).

### 4. `umask` (Default Permissions for New Files)

When a new file or directory is created, Linux starts with a maximum base permission and masks out (removes) the bits listed in `umask`:

- **File base**: `666` (`rw-rw-rw-` — Linux never auto-grants `x` on new files for security)
- **Directory base**: `777` (`rwxrwxrwx`)

| `umask` Value | New File Permissions | New Directory Permissions | Common Usage |
| :--- | :--- | :--- | :--- |
| `0022` (or `022`) | `644` (`rw-r--r--`) | `755` (`rwxr-xr-x`) | Standard server/root default |
| `0002` (or `002`) | `664` (`rw-rw-r--`) | `775` (`rwxrwxr-x`) | Default for interactive users on Ubuntu & RHEL (User Private Groups) |
| `0027` (or `027`) | `640` (`rw-r-----`) | `750` (`rwxr-x---`) | Hardened servers (CIS benchmarks) — blocks `others` completely |

> **Technical note**: `umask` uses bitwise AND-NOT (`base & ~umask`), not plain arithmetic subtraction. For example, `umask 033` on a file base `666` produces `644` (removing `w` and `x` leaves `r`), not `633`.

### 5. Special Permissions (`SUID`, `SGID`, Sticky Bit)

Special permissions sit in an optional **4th leading octal digit**:

| Special Bit | Octal | Symbolic | On a File | On a Directory | `ls -l` Indicator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SUID** | `4000` | `u+s` | Executable runs as the **file owner** (e.g., `/usr/bin/passwd` runs as `root`) | Ignored on Linux | `s` (or `S` if no `u+x`) in owner field |
| **SGID** | `2000` | `g+s` | Executable runs as the **file group** | **New files/subdirs inherit the directory's group** | `s` (or `S` if no `g+x`) in group field |
| **Sticky Bit** | `1000` | `o+t` | Ignored on modern Linux | **Only file owner, dir owner, or `root` can delete/rename files** (e.g., `/tmp`) | `t` (or `T` if no `o+x`) in others field |

> **Security note**: The Linux kernel ignores `SUID` and `SGID` on interpreted shell scripts (`#!/bin/bash`) to prevent privilege-escalation attacks.

### 6. ACLs (Access Control Lists) Basics

Standard permissions support only **one user** and **one group**. When you need to give a second user (`bob`) or a second group (`auditors`) specific access without opening permissions to `others`, use **POSIX ACLs**:

- Files with an active ACL display a **`+`** sign in `ls -l` (for example, `-rw-r-----+`).
- The **ACL mask** sets the maximum effective permission any named user, group owner, or named group can exercise.
- **Default ACLs (`d:`)** on a directory automatically apply those ACL rules to any newly created files and subdirectories inside it.

---

## Practical Linux Commands

### 1. Inspecting Permissions and Identity (`ls`, `stat`, `id`)

- **Privileges required**: Normal user (for paths you can traverse).

```bash
ls -ld /var/www/html
stat /var/www/html/index.html
id
```

Expected output:

```text
drwxr-xr-x 2 www-data www-data 4096 Nov 26 10:00 /var/www/html

  File: /var/www/html/index.html
  Size: 612             Blocks: 8          IO Block: 4096   regular file
Access: (0644/-rw-r--r--)  Uid: (   33/www-data)   Gid: (   33/www-data)

uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo),33(www-data)
```

- `ls -ld` shows the directory's own permissions instead of listing its contents.
- `stat` shows both octal (`0644`) and symbolic (`-rw-r--r--`) permissions along with numeric UID/GID.
- `id` confirms which groups your current session actually belongs to (crucial after adding a user to a group—new group memberships require re-login or `newgrp`).

> **Distro difference**: Admin users belong to the `sudo` group on **Ubuntu/Debian**, and the `wheel` group on **RHEL/Rocky Linux**. Web server users are `www-data` on **Ubuntu/Debian** and `apache` (Apache `httpd`) or `nginx` (Nginx) on **RHEL/Rocky Linux**.

---

### 2. Changing Permissions (`chmod`)

- **Privileges required**: File owner or `sudo`/`root`.
- **Key options**: `-R` (recursive), `-c` (report only changed files).

```bash
# Numeric mode: secure a private SSH key
chmod 600 ~/.ssh/id_ed25519

# Numeric mode: make a deployment script executable by owner and group only
chmod 750 /opt/scripts/deploy.sh

# Symbolic mode: remove write access from group and others
chmod go-w /etc/app/config.yaml

# Safe recursive update: directories get +x, files only keep x if already executable
chmod -R u=rwX,g=rX,o= /srv/app
```

Expected output (with `-c` flag, e.g., `chmod -c 750 /opt/scripts/deploy.sh`):

```text
mode of '/opt/scripts/deploy.sh' changed from 0644 (rw-r--r--) to 0750 (rwxr-x---)
```

---

### 3. Changing Ownership (`chown` and `chgrp`)

- **Privileges required**: Changing the user owner **always requires `sudo`/`root`**. Changing only the group (`chgrp` or `chown :group`) can be done by the file owner *if* they belong to the target group; otherwise `sudo`/`root` is required.
- **Key options**: `-R` (recursive), `--reference=FILE` (copy ownership from another file).

```bash
# Change both user and group (Ubuntu/Debian web root example)
sudo chown -R www-data:www-data /var/www/myapp

# RHEL/Rocky Linux Apache web root equivalent
sudo chown -R apache:apache /var/www/myapp

# Change only the group using chown or chgrp
sudo chown :devops /srv/shared
sudo chgrp -R devops /srv/shared
```

Verify with `ls -ld /srv/shared`:

```text
drwxr-xr-x 2 root devops 4096 Nov 26 10:20 /srv/shared
```

---

### 4. Viewing and Setting `umask`

- **Privileges required**: Normal user (affects current shell session) or `sudo` (when editing system profiles like `/etc/login.defs` or `/etc/profile`).

```bash
umask
umask -S
umask 027
touch test.txt && mkdir test_dir
ls -ld test.txt test_dir
```

Expected output:

```text
0022
u=rwx,g=rx,o=rx
-rw-r----- 1 ubuntu ubuntu    0 Nov 26 10:25 test.txt
drwxr-x--- 2 ubuntu ubuntu 4096 Nov 26 10:25 test_dir
```

- `umask 027` sets the mask for the **current shell session only**. To persist it for a user, add `umask 027` to `~/.bashrc` (or system-wide in `/etc/profile` / `/etc/login.defs`).

---

### 5. Setting Special Permissions (`SUID`, `SGID`, Sticky Bit)

- **Privileges required**: File/directory owner or `sudo`/`root` (note: non-root users cannot set `SUID` on files they do not own, and `root` is normally needed for shared system directories).

```bash
# Set SGID on a shared team directory so new files inherit the 'devops' group
sudo chmod 2775 /srv/devops-shared
# Or symbolically:
sudo chmod g+s /srv/devops-shared

# Set Sticky Bit on a shared upload/drop directory
sudo chmod 1777 /srv/dropzone
# Or symbolically:
sudo chmod +t /srv/dropzone

# Inspect existing SUID binaries (e.g., passwd)
ls -l /usr/bin/passwd /srv/devops-shared -d /srv/dropzone -d
```

Expected output:

```text
-rwsr-xr-x 1 root root   68208 Feb  6 12:00 /usr/bin/passwd
drwxrwsr-x 2 root devops  4096 Nov 26 10:30 /srv/devops-shared
drwxrwxrwt 2 root root    4096 Nov 26 10:30 /srv/dropzone
```

- Notice `s` in `/usr/bin/passwd` (SUID), `s` in `/srv/devops-shared` group slot (SGID), and `t` in `/srv/dropzone` others slot (Sticky Bit).

---

### 6. Managing ACLs (`getfacl` and `setfacl`)

- **Privileges required**: File owner or `sudo`/`root`.
- **Package installation (if missing on minimal images)**:
  - Ubuntu/Debian: `sudo apt update && sudo apt install -y acl`
  - RHEL/Rocky Linux: `sudo dnf install -y acl`

```bash
# Grant user 'deployer' read+write+execute on a specific app directory without changing owner/group
sudo setfacl -m u:deployer:rwx /var/www/app/releases

# Set a default ACL so future files inside inherit read-only access for 'auditors' group
sudo setfacl -d -m g:auditors:r-x /var/log/myapp

# View ACLs
getfacl /var/www/app/releases

# Remove a specific user ACL entry
sudo setfacl -x u:deployer /var/www/app/releases

# Remove all extended ACLs from a file
sudo setfacl -b /var/www/app/releases
```

Expected `getfacl` output:

```text
# file: var/www/app/releases
# owner: www-data
# group: www-data
user::rwx
user:deployer:rwx
group::r-x
mask::rwx
other::---
```

- `ls -l /var/www/app` will now show `drwxrwx---+` (the `+` signals active ACLs).

---

## Real-World DevOps Use Cases

### Scenario 1: AWS EC2 SSH Key Permissions and Bastion Access

When launching an AWS EC2 instance (`ubuntu` on Ubuntu AMIs, `ec2-user` on Amazon Linux/RHEL, `rocky` on Rocky Linux), AWS issues a `.pem` private key. If that key has loose permissions (like `644`), the OpenSSH client **refuses to connect** because other local users could read your private key. Similarly, on the EC2 server itself, SSH daemon (`sshd`) uses `StrictModes yes` and rejects public-key logins if `~/.ssh` or `~/.ssh/authorized_keys` is writable by group or others.

```bash
# On your local workstation / CI runner
chmod 400 ~/keys/prod-ec2.pem
ssh -i ~/keys/prod-ec2.pem ubuntu@203.0.113.10

# On the EC2 server (fixing a broken authorized_keys setup)
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### Scenario 2: Shared CI/CD Deployment Directory with Web Server Isolation

Suppose a CI/CD user (`deploy`) pushes new builds into `/var/www/api`, while Nginx (`www-data` on Ubuntu or `nginx` on RHEL/Rocky) needs to read and serve static assets, and the app needs to write logs to `/var/www/api/logs`.

If `deploy` uploads files without group coordination, files belong to `deploy:deploy` and Nginx may fail or `deploy` may be unable to overwrite files created by Nginx.

**Production solution using Group Ownership + SGID + Least Privilege:**

```bash
# 1. Add 'deploy' user to the web server group (Ubuntu: www-data | RHEL/Rocky: nginx)
sudo usermod -aG www-data deploy

# 2. Set ownership to deploy user and web group, with SGID on directories
sudo chown -R deploy:www-data /var/www/api
sudo find /var/www/api -type d -exec chmod 2750 {} +
sudo find /var/www/api -type f -exec chmod 0640 {} +

# 3. Allow the web/app group write access ONLY on the logs directory
sudo chmod 2770 /var/www/api/logs
```

- Result: `deploy` can release code, Nginx can read `/var/www/api` (and write logs), new subdirectories/files automatically inherit `www-data` via `SGID` (`2750`/`2770`), and `others` have zero access (`0`).

---

## Troubleshooting

| Symptom / Error | Common Root Cause | How to Investigate | Safe Fix |
| :--- | :--- | :--- | :--- |
| `Permission denied` on `cd /app/sub` or reading a file | Missing `x` bit on a parent directory, or wrong user/group match | `namei -l /app/sub/file` (checks every directory in the path) | Grant `x` on parent directory (`chmod o+x` or fix group ownership + `g+rx`) |
| `UNPROTECTED PRIVATE KEY FILE!` in SSH | Private key (`.pem` or `id_rsa`) readable by group/others | `ls -l ~/.ssh/prod.pem` | `chmod 600` (or `400`) on key; `chmod 700 ~/.ssh` |
| `Permission denied` running `./script.sh` | Missing execute bit (`x`), or filesystem mounted `noexec` | `ls -l script.sh` and `mount \| grep noexec` | `chmod +x script.sh` (or move off `noexec` mount like `/tmp`) |
| `sudo` or user cannot delete a file inside `/tmp` or shared dir | Sticky bit (`t`) is active on directory, or immutable attribute set | `ls -ld /dir` and `lsattr /dir/file` | Delete as file owner or `sudo`; if `i` flag in `lsattr`, run `sudo chattr -i` |
| User was added to a group, but still gets `Permission denied` | Existing login shell still holds old group list | Run `id` in the user's active session | Log out and back in (or run `newgrp <group>`) |
| Permissions look right in `ls -l`, yet access fails | Active ACL `mask`, or SELinux/AppArmor blocking access | `getfacl <path>`; on RHEL/Rocky check `getenforce` & `/var/log/audit/audit.log` | Fix ACL mask (`setfacl -m m::rwx`) or restore SELinux context (`restorecon -Rv <path>`) |

> **Tip**: `namei -l /full/path/to/file` is one of the fastest Linux commands for debugging permissions—it prints the owner, group, and `rwx` bits of every directory component along the path in one shot.

---

## Best Practices

1. **Follow the Principle of Least Privilege**: Start restrictive (`600`/`640` for files, `750` for directories) and grant only the access required by the specific user or service.
2. **NEVER run `chmod -R 777` in production**: It lets every local user and compromised process read, alter, and execute your files—and breaks SSH (`sshd` rejects `777` home/key directories) and some sudoers/config checks.
3. **Separate `files` and `directories` when applying recursive `chmod`**: Do not run `chmod -R 755` on data folders because it marks every text/config file as executable. Use `chmod -R u=rwX,g=rX,o=` or `find ... -type d` / `find ... -type f`.
4. **Use groups + `SGID` for shared directories**: Avoid sharing login accounts or running services as `root`.
5. **Lock down secrets immediately**: `.env` files, database credentials, TLS private keys, and `~/.ssh/id_*` should be `600` (or `640` if a dedicated service group needs read-only access).
6. **Audit `SUID`/`SGID` binaries periodically**: Unexpected `SUID` files are a major privilege-escalation risk (`find / -perm /6000 -type f 2>/dev/null`).
7. **Always quote or double-check paths before `chown -R` / `chmod -R`**: A typo like `chown -R user:group / etc/app` (with an accidental space) will break system-wide permissions.

---

## Interview Preparation

### Q1. What is the difference between `chmod 644` and `chmod 755`, and when do you use each?
**Answer:** `644` (`rw-r--r--`) allows the owner to read and write, and group/others to read only—used for regular data, web assets, and non-secret config files. `755` (`rwxr-xr-x`) adds execute (`x`) for all three—used for directories (so users can `cd` into them) and executable scripts/binaries.

### Q2. Why can a user sometimes delete a file even when `ls -l` shows the file itself is read-only (`-r--r--r--`)?
**Answer:** Deleting or renaming a file modifies the **directory's file list**, not the file's data blocks. If the user has **write + execute (`wx`)** permission on the **parent directory** (and the sticky bit is not set on that directory), they can unlink/delete the file regardless of the file's own `rwx` bits.

### Q3. Explain SUID, SGID, and Sticky Bit with one real-world Linux example for each.
**Answer:**
- **SUID (`4000`)**: Runs an executable with the file owner's privileges—for example, `/usr/bin/passwd` runs as `root` so normal users can update `/etc/shadow`.
- **SGID (`2000`)**: Most commonly placed on shared directories (`/srv/team`) so every newly created file and subdirectory automatically inherits the directory's group instead of the creator's primary group.
- **Sticky Bit (`1000`)**: Placed on world-writable shared directories like `/tmp` (`drwxrwxrwt`) so users can create files there, but only the file owner, directory owner, or `root` can delete or rename them.

### Q4. Scenario: A developer ran `chmod -R 777 /var/www/app` to "fix" an error, and now security flags it (and SSH/tools complain). How do you safely remediate it?
**Answer:** Never leave `777` in place. First, inspect what the app actually needs (read-only code vs. writable uploads/logs). Then restore least-privilege ownership (`chown -R deploy:www-data /var/www/app` on Ubuntu or `deploy:nginx` on RHEL/Rocky), reset directories to `750` (`find /var/www/app -type d -exec chmod 750 {} +`), reset regular files to `640` (`find /var/www/app -type f -exec chmod 640 {} +`), explicitly add `+x` only to legitimate binaries/scripts, and grant `770` (or `2770`) only to specific writable folders like `logs/` or `uploads/`.

### Q5. Scenario: You gave user `alice` permissions on `/srv/reports/q4.csv` via group `finance`, and `alice` is in `finance`, yet she still gets `Permission denied`. What do you check?
**Answer:** Check three things in order:
1. **Path traversal**: Run `namei -l /srv/reports/q4.csv` to verify `alice` has at least `x` on `/` -> `/srv` -> `/srv/reports`.
2. **Owner priority & active session**: Check if `alice` is actually the **file owner** with `000` owner bits (owner beats group!), and run `id` in her shell to confirm `finance` is active in her current login session.
3. **ACLs / MAC**: Run `getfacl /srv/reports/q4.csv` to see if an ACL `mask` is blocking group permissions, and on RHEL/Rocky check SELinux denials (`ausearch -m avc -ts recent` or `ls -Z`).

---

## Quick Revision

### Key Takeaways

- **Identity order**: `root` -> Owner (`u`) -> Group (`g`) -> Others (`o`); first match wins.
- **Directory rule**: You need `x` on every parent directory just to reach a file, and `w+x` on the parent directory to create/delete files.
- **Octal math**: `r = 4`, `w = 2`, `x = 1`.
- **Special bits**: `4` = SUID (run as owner), `2` = SGID (inherit group on dirs), `1` = Sticky Bit (protect deletes in `/tmp`-like dirs).
- **ACLs**: Use `setfacl`/`getfacl` when one owner and one group aren't enough; look for `+` in `ls -l`.

### Commands Cheat Sheet

| Command | Purpose | Example | Requires `sudo`? |
| :--- | :--- | :--- | :--- |
| `ls -l` / `ls -ld` | View permissions & ownership | `ls -ld /var/www/app` | Usually no |
| `namei -l` | Trace permissions along full path | `namei -l /var/www/app/index.html` | Usually no |
| `stat` | Detailed octal/symbolic & UID/GID info | `stat ~/.ssh/id_ed25519` | Usually no |
| `chmod` | Change `rwx` and special bits | `chmod 640 config.yml` / `chmod -R u=rwX,g=rX,o= dir/` | Owner or `sudo` |
| `chown` | Change user and/or group owner | `sudo chown -R www-data:www-data /var/www` | Yes (for user changes) |
| `chgrp` | Change group owner only | `sudo chgrp -R devops /srv/shared` | Owner (if in group) or `sudo` |
| `umask` | View/set default creation mask | `umask 027` | No (session) / Yes (system-wide) |
| `getfacl` | View POSIX ACLs | `getfacl /srv/data` | Usually no |
| `setfacl` | Add/modify/remove ACLs | `sudo setfacl -m u:alice:rw /srv/data` | Owner or `sudo` |

### What to Remember for Actual DevOps Work

- **Ubuntu/Debian vs. RHEL/Rocky Linux**: Remember `www-data` vs. `apache`/`nginx`, `sudo` group vs. `wheel` group, and SELinux on RHEL/Rocky (where `Permission denied` can happen even when `rwx` is correct).
- **AWS EC2**: Always keep `.pem` keys at `400` or `600`, and verify `~/.ssh` (`700`) and `authorized_keys` (`600`) when debugging SSH failures.
- **Never take the `777` shortcut**: Fix the actual ownership, group, `SGID`, or ACL instead.
