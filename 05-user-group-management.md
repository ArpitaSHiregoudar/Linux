# Linux User and Group Management: Controlling Who Can Do What

Understanding how Linux identifies users, organizes them into teams, and enforces permissions across servers and cloud infrastructure.

---

## What is it?

Think of a Linux server like a modern corporate office building:

- **Users** are individual employees. Each employee has a unique badge ID, a personal desk (home directory), and specific doors they are allowed to open.
- **Groups** are departments (such as `developers`, `devops`, or `billing`). Instead of programming every door lock for 50 individual employees, building security grants access to the `developers` group—and anyone in that group gets access automatically.
- **The `root` user** is the building master keyholder. `root` can open every door, read every file, and change any rule on the system.

In technical terms, **User and Group Management** is how Linux handles **authentication** (proving who you are) and **authorization** (deciding what files, commands, and resources you are allowed to touch).

### Key Terms at a Glance

| Term | Plain-English Meaning | Technical Detail |
| :--- | :--- | :--- |
| **User** | An individual identity on the system | Can be a human (e.g., `alice`) or a background service (e.g., `nginx`, `postgres`). |
| **UID (User ID)** | The number Linux actually uses to identify a user | Linux tracks numbers internally, not names. `root` is always UID `0`. |
| **Group** | A collection of users sharing permissions | Simplifies file and command access control across teams. |
| **GID (Group ID)** | The numeric ID of a group | Stored in `/etc/group` and attached to every file and process. |
| **Primary Group** | A user's default group | Every new file a user creates belongs to their primary group by default. |
| **Supplementary Group** | Extra groups a user belongs to | Grants additional permissions (e.g., `docker`, `sudo`, or `wheel`). |
| **`root` (Superuser)** | The all-powerful administrator account | Has UID `0` and GID `0`; bypasses normal file permission checks. |
| **`sudo`** | Temporary, logged admin elevation | Lets trusted users run specific privileged commands as `root` (or another user). |

---

## Why is it needed?

Linux is built from the ground up as a **multi-user operating system**. Even if only one DevOps engineer logs into a server, dozens of background services (web servers, databases, monitoring agents) are running on it at the same time.

Without proper user and group management:

1. **No Blast-Radius Containment:** If a web app like Nginx ran as `root` and got compromised by an attacker, the attacker would immediately own the entire server. Running Nginx as a restricted service user limits the damage.
2. **No Accountability (Audit Trail):** If 10 engineers share the `root` password, logs cannot tell you *who* deleted a production database or restarted a service at 2:00 AM. Individual accounts with `sudo` log exactly which user ran which command.
3. **Painful Access Control:** Managing permissions user by user across hundreds of files does not scale. Groups let administrators onboard or offboard an engineer cleanly by adding or removing their account.
4. **Cloud & Compliance Requirements:** Security frameworks (SOC 2, ISO 27001, PCI-DSS) and cloud environments require least-privilege access, traceable admin actions, and separate identities for automation tools like Ansible, Terraform, or CI/CD runners.

---

## How does it work?

When you log into a Linux server or run a privileged command, Linux checks plain-text configuration databases in `/etc/` rather than guessing names.

### Step-by-Step Working Process

1. **Identity Lookup (`/etc/passwd`):** When you type a username (e.g., `deploy`), Linux looks up `/etc/passwd` to find your numeric **UID**, primary **GID**, **home directory**, and **default shell**.
2. **Credential Verification (`/etc/shadow`):** For password logins, Linux checks `/etc/shadow` (which only `root` or shadow-privileged processes can read) to compare the cryptographic hash of your typed password against the stored hash. *(In cloud servers, SSH keys in `~/.ssh/authorized_keys` usually replace password logins.)*
3. **Group Resolution (`/etc/group`):** Linux assigns your primary GID from `/etc/passwd` and scans `/etc/group` to collect all supplementary groups you belong to.
4. **Permission Enforcement:** Every time you open a file or execute a program, the Linux kernel compares your process's **UID** and **GIDs** against the file's owner, group, and permission bits.
5. **Privilege Escalation (`sudo` / `su`):** If you run `sudo <command>`, the `sudo` binary checks `/etc/sudoers` and `/etc/sudoers.d/*` to verify whether your user or group is authorized to run that command—and logs the action.

```mermaid
flowchart TD
    A["User logs in or runs a command"] --> B["Lookup UID, GID, Home, Shell in /etc/passwd"]
    B --> C{"Password check needed?"}
    C -- "Yes" --> D["Verify password hash in /etc/shadow"]
    C -- "No (SSH Key / Active Session)" --> E["Load Primary GID + Supplementary Groups from /etc/group"]
    D --> E
    E --> F{"Running with sudo?"}
    F -- "No" --> G["Kernel checks file access using User UID & GIDs"]
    F -- "Yes" --> H["Check rules in /etc/sudoers and /etc/sudoers.d/"]
    H --> I{"Rule matches?"}
    I -- "Yes" --> J["Log event and execute command as root (UID 0)"]
    I -- "No" --> K["Deny access and log security alert"]
```

---

## Important Concepts

### 1. The Three Core Identity Files

Linux stores local user and group data in three critical files:

#### `/etc/passwd` (User Account Metadata — Readable by All)
Contains one line per user with **7 colon-separated fields**:

```text
alice:x:1001:1001:Alice DevOps:/home/alice:/bin/bash
nginx:x:998:996:Nginx web server:/var/cache/nginx:/sbin/nologin
```

| Field | Example (`alice`) | Meaning |
| :--- | :--- | :--- |
| 1. Username | `alice` | Login name |
| 2. Password placeholder | `x` | Indicates the hashed password lives safely in `/etc/shadow` |
| 3. UID | `1001` | Numeric User ID |
| 4. Primary GID | `1001` | Numeric Primary Group ID |
| 5. Comment (GECOS) | `Alice DevOps` | Optional description (full name, role, etc.) |
| 6. Home Directory | `/home/alice` | Starting directory upon login |
| 7. Login Shell | `/bin/bash` | Shell launched at login (`/sbin/nologin` or `/usr/sbin/nologin` blocks interactive login) |

#### `/etc/shadow` (Password Hashes & Aging — Restricted to `root`)
Contains one line per user with **9 colon-separated fields** so regular users cannot steal and crack password hashes:

```text
alice:$y$j9T$AbCdEf123456...:19980:0:99999:7:::
nginx:!:19950:0:99999:7:::
```

- **Password hash prefixes:** Modern systems use `$y$` (`yescrypt`) or `$6$` (`SHA-512`).
- **Locked/Disabled password markers:** `!`, `!!`, or `*` in the second field means password login is disabled (common for service accounts and SSH-key-only cloud users).
- **Aging fields (`19980:0:99999:7:::`):** Days since Jan 1, 1970 of last change, minimum days between changes, maximum validity days, warning days before expiry, inactive grace days, and account expiration date.

#### `/etc/group` (Group Definitions — Readable by All)
Contains one line per group with **4 colon-separated fields**:

```text
developers:x:1005:alice,bob
sudo:x:27:ubuntu,alice
```

| Field | Example | Meaning |
| :--- | :--- | :--- |
| 1. Group Name | `developers` | Name of the group |
| 2. Password placeholder | `x` | Group passwords are rarely used today |
| 3. GID | `1005` | Numeric Group ID |
| 4. Member List | `alice,bob` | Comma-separated **supplementary** members (users whose *primary* GID is `1005` do not need to appear here) |

### 2. Standard UID Ranges

| UID Range | Account Type | Purpose |
| :--- | :--- | :--- |
| `0` | `root` | Superuser with unrestricted system privileges |
| `1–999` | System / Service Accounts | Created by packages (`www-data`, `nginx`, `mysql`, `sshd`); typically have no login shell |
| `1000+` | Regular Human Users | Interactive login accounts created by admins (`ubuntu`, `ec2-user`, `alice`) |

> **Note:** On older RHEL/CentOS 6 systems, regular users started at UID `500`. On all modern distributions (Ubuntu, Debian, RHEL 7/8/9, Rocky Linux 8/9), regular users start at UID `1000`.

### 3. `su` vs `sudo`

| Feature | `su` (Substitute User) | `sudo` (Superuser Do) |
| :--- | :--- | :--- |
| **Whose password is asked?** | Target user's password (e.g., `root` password) | Your *own* user password |
| **Scope** | Switches your entire shell session | Runs a single command (or opens a temporary root shell with `sudo -i`) |
| **Granularity** | All-or-nothing access | Can restrict a user to specific commands only (e.g., `systemctl restart nginx`) |
| **Auditing** | Poor (harder to trace individual actions after switching) | Strong (every command is logged with username and timestamp) |
| **Production Preference** | Avoid for daily admin work | Standard industry practice |

### 4. `/etc/sudoers` and `/etc/sudoers.d/`

The `/etc/sudoers` file controls who can use `sudo`. A typical rule follows this syntax:

```text
who    where=(run_as_user:run_as_group)    commands
```

Example entries:

```text
# Allow members of the sudo group (Ubuntu/Debian) to run any command
%sudo   ALL=(ALL:ALL) ALL

# Allow members of the wheel group (RHEL/Rocky) to run any command
%wheel  ALL=(ALL) ALL

# Allow user 'deploy' to restart only nginx without a password prompt
deploy  ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

- `%` before a name means a **group** (`%sudo`, `%wheel`, `%devops`).
- **Always** edit `/etc/sudoers` with `visudo` (never raw `vi` or `nano`), or place custom rules in `/etc/sudoers.d/<filename>` with `0440` permissions. `visudo` checks syntax before saving so a typo will not lock everyone out of `sudo`.

---

## Practical Linux Commands

### 1. Inspecting Current Identity (`id`, `whoami`, `groups`)

**Permissions needed:** Normal user (no `sudo` required).

```bash
id
```

**Expected Output:**

```text
uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo),1005(developers)
```

**What this means:**
- `uid=1001(alice)`: Effective user is `alice` with UID `1001`.
- `gid=1001(alice)`: Primary group is `alice` with GID `1001`.
- `groups=...`: `alice` belongs to her primary group (`alice`) plus supplementary groups `sudo` (admin privileges on Ubuntu/Debian) and `developers`.

You can also inspect another user without switching accounts:

```bash
id nginx
```

```text
uid=998(nginx) gid=996(nginx) groups=996(nginx)
```

---

### 2. Creating Users (`useradd` vs `adduser`)

**Permissions needed:** `sudo` / `root`.

#### Distribution Difference: Ubuntu/Debian vs RHEL/Rocky Linux

| Command | Ubuntu / Debian | RHEL / Rocky Linux |
| :--- | :--- | :--- |
| **`useradd`** | Low-level binary. Does **not** create `/home/<user>` unless `-m` is passed, and defaults shell to `/bin/sh` unless `-s /bin/bash` is passed. | Creates `/home/<user>` and sets `/bin/bash` by default (controlled by `/etc/login.defs`). |
| **`adduser`** | Interactive, beginner-friendly Perl wrapper that creates home dir, sets bash, and prompts for password. | Simply a symbolic link to `useradd` (non-interactive). |

Because `useradd` with explicit flags works identically across **both** Ubuntu/Debian and RHEL/Rocky Linux, automation scripts and DevOps engineers prefer `useradd`:

```bash
sudo useradd -m -s /bin/bash -c "Alice DevOps" alice
```

- `-m`: Create the user's home directory (`/home/alice`) and copy skeleton config files from `/etc/skel`.
- `-s /bin/bash`: Set Bash as the login shell.
- `-c "Alice DevOps"`: Add a comment/full name in `/etc/passwd`.

**Creating a non-login service account (for an app or microservice):**

```bash
sudo useradd -r -s /usr/sbin/nologin appservice
```

- `-r`: Create a system account (assigns a UID below `1000` and skips creating a home directory by default).
- `-s /usr/sbin/nologin`: Blocks interactive shell login. *(Note: `/sbin/nologin` also works on RHEL/Rocky and modern Ubuntu via `/sbin` symlink.)*

---

### 3. Setting and Managing Passwords (`passwd`)

**Permissions needed:**
- Normal user: Can change only **their own** password (`passwd`).
- `sudo` / `root`: Can set, lock, unlock, or inspect **any** user's password.

```bash
sudo passwd alice
```

**Expected Output:**

```text
New password:
Retype new password:
passwd: password updated successfully
```

**Useful `passwd` management flags:**

```bash
sudo passwd -S alice    # Check password status (L=locked, P=usable password, NP=no password)
sudo passwd -l alice    # Lock password login (inserts '!' in /etc/shadow)
sudo passwd -u alice    # Unlock password login
```

**Expected Output of `passwd -S alice`:**

```text
alice P 2026-11-26 0 99999 7 -1
```

---

### 4. Creating Groups (`groupadd`)

**Permissions needed:** `sudo` / `root`.

```bash
sudo groupadd developers
```

Verify it in `/etc/group`:

```bash
getent group developers
```

**Expected Output:**

```text
developers:x:1005:
```

---

### 5. Modifying Users & Group Memberships (`usermod`)

**Permissions needed:** `sudo` / `root`.

#### Distribution Difference for Admin Group:
- **Ubuntu / Debian:** Add users to the **`sudo`** group.
- **RHEL / Rocky Linux:** Add users to the **`wheel`** group.

**Add `alice` to `developers` and grant `sudo` access (Ubuntu/Debian):**

```bash
sudo usermod -aG developers,sudo alice
```

**On RHEL / Rocky Linux:**

```bash
sudo usermod -aG developers,wheel alice
```

> **CRITICAL WARNING:** Always use `-aG` (`-a` = append, `-G` = supplementary groups). If you run `sudo usermod -G developers alice` **without `-a`**, Linux **removes** `alice` from all other supplementary groups (including `sudo` or `wheel`), which can instantly break her admin access!

**Other useful `usermod` options:**

```bash
sudo usermod -s /bin/zsh alice        # Change login shell
sudo usermod -L alice                # Lock user password
sudo usermod -U alice                # Unlock user password
sudo usermod -e 2026-12-31 alice     # Set account expiration date (great for contractors)
```

Verify changes with `id alice`:

```text
uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo),1005(developers)
```

*(Note: If `alice` is already logged in, she must log out and back in—or run `newgrp developers`—for the new group membership to take effect in her active session.)*

---

### 6. Switching Users (`su`) and Running Privileged Commands (`sudo`)

**Switching users with `su`:**

```bash
su - alice
```

- Always include the hyphen (`-` or `-l`). `su - alice` starts a fresh login shell, loads `alice`'s environment variables, and moves into `/home/alice`. Running `su alice` without `-` keeps the previous user's environment and directory, which often causes confusing permission errors.
- **Permissions needed:** Requires `alice`'s password unless you are already `root` (or run `sudo su - alice`).

**Running commands with `sudo`:**

```bash
sudo -l                              # List what commands YOUR user is allowed to run via sudo
sudo systemctl status sshd           # Run a single privileged command as root
sudo -u postgres psql                # Run a command specifically as the 'postgres' user
sudo -i                              # Start an interactive root login shell (when doing multi-step admin work)
```

**Expected Output of `sudo -l`:**

```text
Matching Defaults entries for alice on prod-web-01:
    env_reset, mail_badpass, secure_path=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

User alice may run the following commands on prod-web-01:
    (ALL : ALL) ALL
```

---

### 7. Editing `sudo` Rules Safely (`visudo`)

**Permissions needed:** `sudo` / `root`.

```bash
sudo visudo
```

Or create a modular drop-in file (cleaner for automation like Ansible):

```bash
sudo visudo -f /etc/sudoers.d/deploy-nginx
```

Inside `/etc/sudoers.d/deploy-nginx`:

```text
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl reload nginx, /usr/bin/systemctl restart nginx
```

Save and exit. `visudo` automatically validates syntax before applying the file.

---

### 8. Deleting Users and Groups (`userdel`, `groupdel`)

**Permissions needed:** `sudo` / `root`.

```bash
sudo userdel -r bob       # Deletes user 'bob' AND removes /home/bob and mail spool
sudo groupdel developers  # Deletes group 'developers' (fails if it is still a user's primary group)
```

> **Production Tip:** Before running `userdel -r`, check if the departing user owns important files outside `/home/bob` (e.g., `/var/www/` or `/opt/scripts/`) using `sudo find / -user bob 2>/dev/null`. Also check if any running processes belong to `bob`.

---

## Real-World DevOps Use Cases

### Scenario 1: Onboarding a New Engineer on AWS EC2 Instances

When you launch a fresh AWS EC2 instance, AWS provides one default privileged user depending on the AMI:
- **Ubuntu AMI:** `ubuntu`
- **Amazon Linux / RHEL AMI:** `ec2-user`
- **Rocky Linux AMI:** `rocky`
- **Debian AMI:** `admin`

Sharing the single `ubuntu` or `ec2-user` SSH private key across a team of 6 engineers is a major security risk: if one engineer leaves, you have to rotate the key for everyone, and logs only show `ubuntu` running `sudo`.

**Production Solution:**
1. Create individual accounts (`alice`, `bob`) on the EC2 instances using Ansible, Terraform, or cloud-init:
   ```bash
   sudo useradd -m -s /bin/bash alice
   sudo usermod -aG sudo alice          # Use 'wheel' on RHEL/Rocky/Amazon Linux
   ```
2. Add each engineer's personal SSH public key to `/home/alice/.ssh/authorized_keys` (`chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/authorized_keys`, owned by `alice:alice`).
3. Keep password authentication disabled (`/etc/ssh/sshd_config` -> `PasswordAuthentication no`), so engineers authenticate with SSH keys and only need `sudo` rules tailored to their role.
4. When `bob` leaves the company, you revoke his access cleanly with `sudo usermod -L bob` (or `userdel -r bob`) and remove his `authorized_keys` without disrupting anyone else.

### Scenario 2: Least-Privilege CI/CD Deployment User (GitHub Actions / Jenkins)

Suppose your CI/CD pipeline SSHes into a production server to deploy a web application and reload Nginx. Giving the CI/CD `deploy` user full `sudo ALL` access means a leaked CI secret gives attackers complete `root` control over the server.

**Production Solution:**
1. Create a dedicated `deploy` user and a shared `webdeploy` group:
   ```bash
   sudo groupadd webdeploy
   sudo useradd -m -s /bin/bash -G webdeploy deploy
   ```
2. Give `webdeploy` ownership of only the application release directory (`/var/www/myapp`) instead of root access:
   ```bash
   sudo chown -R root:webdeploy /var/www/myapp
   sudo chmod -R 2775 /var/www/myapp
   ```
3. Grant `deploy` passwordless `sudo` for **only** the exact Nginx reload/restart command in `/etc/sudoers.d/deploy`:
   ```text
   deploy ALL=(root) NOPASSWD: /usr/bin/systemctl reload nginx
   ```
Now the pipeline can deploy code and reload Nginx automatically, without being able to read `/etc/shadow`, install packages, or alter firewall rules.

---

## Troubleshooting

### Error 1: `alice is not in the sudoers file. This incident will be reported.`

- **Why it happens:** `alice` is not in the `sudo` group (Ubuntu/Debian) or `wheel` group (RHEL/Rocky), or lacks an explicit rule in `/etc/sudoers` / `/etc/sudoers.d/`. Or `alice` was just added to the group and hasn't logged out and back in yet.
- **How to investigate & fix:**
  1. Log in as an existing admin user (`ubuntu`, `ec2-user`, or `root` via console/SSM).
  2. Check `alice`'s groups: `id alice`.
  3. Add her cleanly: `sudo usermod -aG sudo alice` (Ubuntu/Debian) or `sudo usermod -aG wheel alice` (RHEL/Rocky).
  4. Ask `alice` to reconnect her SSH session so her shell refreshes its group tokens.

### Error 2: User Lost `sudo` or Docker Access After Running `usermod`

- **Why it happens:** Someone ran `sudo usermod -G docker alice` instead of `sudo usermod -aG docker alice`. Missing `-a` overwrote all previous supplementary groups.
- **How to investigate & fix:**
  1. Check `/var/log/auth.log` (Ubuntu/Debian) or `/var/log/secure` (RHEL/Rocky) to see what `usermod` ran.
  2. Check `id alice`—you will see only `alice` and `docker`.
  3. Re-add missing groups with `-aG`: `sudo usermod -aG sudo,developers alice` (or `wheel` on RHEL/Rocky).

### Error 3: `syntax error in /etc/sudoers` (`sudo` Refuses to Run for Everyone)

- **Why it happens:** Someone edited `/etc/sudoers` directly with `vim` or `nano` instead of `visudo`, leaving a typo. Now `sudo` rejects all requests—locking out administrators.
- **How to investigate & fix:**
  1. If `root` login is available on a local console, emergency recovery mode, or AWS EC2 serial console / Session Manager, access a root shell directly.
  2. On Ubuntu/Debian, if you have `pkexec` working in a local session, `pkexec visudo` can sometimes recover it; otherwise boot into single-user/recovery mode or attach the root EBS volume to a rescue EC2 instance to fix `/etc/sudoers`.
  3. Validate the file before saving: `visudo -c`.
- **Prevention:** **Never** edit `/etc/sudoers` without `visudo`, and test new `/etc/sudoers.d/` files with `sudo visudo -cf /etc/sudoers.d/myfile` while keeping a second root/sudo SSH window open!

### Error 4: `userdel: user bob is currently used by process 4128`

- **Why it happens:** `bob` still has an active SSH session, background cron job, or running process.
- **How to investigate & fix:**
  1. Inspect running processes for `bob`: `ps -u bob`
  2. Lock the account first so he cannot reconnect: `sudo usermod -L bob` (and remove `~/.ssh/authorized_keys` if using SSH keys).
  3. Terminate his processes safely: `sudo pkill -u bob` (or `sudo killall -u bob`).
  4. Then run `sudo userdel -r bob`.

---

## Best Practices

1. **Follow the Principle of Least Privilege:** Grant users and service accounts only the exact permissions and `sudo` commands they need—nothing more.
2. **Disable Direct `root` SSH Login:** Set `PermitRootLogin no` in `/etc/ssh/sshd_config` (after verifying at least one named `sudo` user works). Require engineers to log in with personal accounts and elevate with `sudo`.
3. **Never Share Accounts:** Every human should have their own user account and SSH key pair so audit logs (`/var/log/auth.log` or `/var/log/secure`) are accurate.
4. **Always Use `visudo` and `/etc/sudoers.d/`:** Drop custom `sudo` rules into `/etc/sudoers.d/` rather than modifying the main `/etc/sudoers` file. It keeps OS upgrades clean and supports configuration management tools.
5. **Lock Down Service Accounts:** Create application users with `useradd -r -s /usr/sbin/nologin <service>` so attackers cannot get an interactive shell even if they compromise that service.
6. **Avoid `NOPASSWD: ALL` in Production:** If a user's terminal or SSH key is compromised, `NOPASSWD: ALL` gives an attacker instant `root` without needing a password. Restrict `NOPASSWD` only to specific, non-destructive commands when automation requires it.
7. **Always Use `-aG` with `usermod`:** Make `-aG` muscle memory so you never accidentally strip existing group memberships.

---

## Interview Preparation

### 1. What is the difference between `/etc/passwd` and `/etc/shadow`?
**Answer:** `/etc/passwd` stores general user account metadata (username, UID, primary GID, comment, home directory, and login shell) and is world-readable because tools like `ls` need to map UIDs to usernames. `/etc/shadow` stores the actual cryptographic password hashes and password-aging policies, and is strictly readable only by `root` (or the `shadow` group) to prevent unauthorized users from copying and cracking password hashes.

### 2. Why should you use `usermod -aG` instead of `usermod -G`?
**Answer:** `usermod -G <group> <user>` replaces the user's entire list of supplementary groups with the specified group(s), accidentally removing them from important groups like `sudo`, `wheel`, or `docker`. Adding `-a` (`--append`) tells `usermod` to keep existing supplementary groups and append the new one.

### 3. What happens if you run `su alice` versus `su - alice`?
**Answer:** `su alice` switches the user ID to `alice` but keeps the previous user's environment variables (`$HOME`, `$PATH`, working directory). `su - alice` (with the hyphen) simulates a full login shell: it switches to `alice`'s home directory and loads `alice`'s own environment files (like `~/.bashrc` or `~/.profile`).

### 4. (Scenario) You added an engineer to the `docker` and `sudo` groups, verified `/etc/group` shows them, yet they still get "permission denied" when running `docker ps`. Why, and how do you fix it?
**Answer:** Group memberships are loaded into a user's process session at login time. Because the engineer was already logged in before `usermod -aG` was run, their active shell does not have the new GIDs yet. They need to log out and log back in (or run `newgrp docker` for the current shell) so the new group membership takes effect.

### 5. (Scenario) A junior engineer needs permission to restart the `nginx` service on a production Rocky Linux server, but should not have full `root` access. How would you configure this safely?
**Answer:** Create a drop-in file using `sudo visudo -f /etc/sudoers.d/junior-nginx` and add a scoped rule using the full binary path:
```text
junior ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```
This lets them check and restart only `nginx` via `sudo`, logs every execution, and prevents them from modifying system files or escalating to a full root shell.

---

## Quick Revision

### Key Takeaways
- Linux identifies users and groups by **UID** and **GID** (`root` = UID `0`; regular users = UID `1000+`; service accounts = `1–999`).
- `/etc/passwd` = account info; `/etc/shadow` = password hashes; `/etc/group` = group memberships.
- **Ubuntu/Debian** admin group is `sudo`; **RHEL/Rocky Linux** admin group is `wheel`.
- Always use `usermod -aG` to add supplementary groups, and always use `visudo` to edit `sudo` rules.

### Commands Cheat Sheet

| Command | Purpose | Permission |
| :--- | :--- | :--- |
| `id` / `id <user>` | Show UID, primary GID, and all groups | Normal user |
| `useradd -m -s /bin/bash <user>` | Create human user with home dir & bash (cross-distro) | `sudo` / `root` |
| `useradd -r -s /usr/sbin/nologin <svc>` | Create non-login system/service user | `sudo` / `root` |
| `passwd <user>` | Set or change a user's password | `sudo` / `root` (or self) |
| `passwd -l <user>` / `passwd -u <user>` | Lock or unlock a user's password | `sudo` / `root` |
| `groupadd <group>` | Create a new group | `sudo` / `root` |
| `usermod -aG <group> <user>` | Append user to a supplementary group | `sudo` / `root` |
| `userdel -r <user>` | Delete user and their home directory | `sudo` / `root` |
| `su - <user>` | Switch user with a full login environment | Target password / `root` |
| `sudo -l` | Check which `sudo` commands you can run | Normal user |
| `sudo visudo` | Safely edit `/etc/sudoers` with syntax validation | `sudo` / `root` |
| `getent passwd <user>` / `getent group <grp>` | Query user or group entries cleanly | Normal user |

### What to Remember for Actual DevOps Work
- Treat `root` like a break-glass emergency key—log in as named users with SSH keys and use `sudo`.
- Keep service permissions isolated (`nologin` shell + dedicated group ownership) so a compromised app never means a compromised server.
- Whenever you automate user provisioning across mixed Linux fleets (Ubuntu + Rocky/RHEL), rely on `useradd -m -s /bin/bash`, check the OS family for `sudo` vs `wheel`, and deploy drop-in files to `/etc/sudoers.d/` validated with `visudo -cf`.
