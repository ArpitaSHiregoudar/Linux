# Package Management
> Installing, updating, configuring, and removing software safely on Linux servers using package managers (`dnf` on Amazon Linux 2023 and `apt` on Ubuntu).

---

## 1. Introduction
- A **package** is a compressed archive containing compiled software binaries, configuration files, and metadata (version, dependencies).
- A **package manager** (`dnf` or `apt`) automates downloading, verifying, installing, updating, and removing packages.
- **Repositories (repos)** are remote servers hosting verified software packages and dependency indexes.
- **Dependencies** are extra libraries or tools a program needs to run — package managers install them automatically.
- **Analogy:** A package manager is like an official app store (Google Play / App Store) for your server — you ask for an app by name, and it downloads the right version, verifies its signature, and installs everything it needs.

---

## 2. Why Is It Needed?
- **Automatic dependency resolution:** Prevents "missing library" errors when deploying tools like Nginx, Python, or Docker.
- **Security and integrity:** Verifies GPG cryptographic signatures so your EC2 instance never runs tampered binaries.
- **Fast, repeatable server setup:** Lets DevOps scripts (EC2 User Data, Ansible, Dockerfiles) install identical software stacks across dozens of servers.
- **Single-command patching:** Updates OS security patches and application packages cleanly without manual compiling.

---

## 3. How It Works
1. Your server stores repository URLs in config files (`/etc/yum.repos.d/` on AL2023, `/etc/apt/sources.list.d/` on Ubuntu).
2. The package manager fetches repo metadata (list of available packages, versions, and dependencies) into a local cache.
3. When you run an install command, it calculates the dependency tree and verifies GPG keys.
4. It downloads `.rpm` (AL2023) or `.deb` (Ubuntu) archives, unpacks files into system directories (`/usr/bin`, `/etc`), and updates the local package database.

```text
+-------------------+      1. Fetch metadata       +----------------------+
|   EC2 Instance    | -------------------------->  |  Remote Repository   |
|  (dnf / apt CLI)  | <--------------------------  | (AL2023 / Ubuntu/3rd)|
+-------------------+   2. Download .rpm / .deb    +----------------------+
         |
         v 3. Verify GPG signature & resolve dependencies
         v 4. Extract binaries/configs & update local DB
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `sudo dnf update -y` / `sudo apt update && sudo apt upgrade -y` | Refresh repo metadata & upgrade packages | Yes |
| `sudo dnf install <pkg> -y` / `sudo apt install <pkg> -y` | Install a package and its dependencies | Yes |
| `sudo dnf remove <pkg> -y` / `sudo apt remove <pkg> -y` | Uninstall a package | Yes |
| `dnf search <term>` / `apt search <term>` | Search available packages in repos | No |
| `dnf info <pkg>` / `apt show <pkg>` | View package version, size, and description | No |
| `dnf list installed` / `apt list --installed` | List all installed packages on the system | No |
| `dnf repolist` / `apt policy` | List enabled software repositories | No |

### Updating Repo Cache & Upgrading Packages
```bash
# Amazon Linux 2023 (dnf automatically refreshes metadata if cache is expired)
sudo dnf check-update
sudo dnf upgrade -y
```
Expected output (realistic, not invented):
```text
Last metadata expiration check: 0:02:14 ago on <timestamp>.
Dependencies resolved.
Nothing to do.
Complete!
```

```bash
# Ubuntu (apt requires refreshing the local package index before upgrading)
sudo apt update
sudo apt upgrade -y
```
Expected output (realistic, not invented):
```text
Hit:1 http://<region>.ec2.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://<region>.ec2.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Reading package lists... Done
Building dependency tree... Done
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
```

### Installing & Inspecting Packages
```bash
# Install tree on Amazon Linux 2023 (use apt install -y tree on Ubuntu)
sudo dnf install -y tree
```
Expected output (realistic, not invented):
```text
Dependencies resolved.
================================================================================
 Package        Architecture     Version                 Repository        Size
================================================================================
Installing:
 tree           x86_64           <version>               amazonlinux       61 k

Transaction Summary
================================================================================
Install  1 Package

Complete!
```

```bash
# Check package details before installing (Ubuntu example; use dnf info nginx on AL2023)
apt show nginx
```
Expected output (realistic, not invented):
```text
Package: nginx
Version: <version>
Priority: optional
Section: web
Maintainer: Ubuntu Developers
Depends: libc6 (...), libpcre2-8-0 (...), libssl3 (...)
Description: small, powerful, scalable web/proxy server
```

### Removing Packages & Cleaning Cache
```bash
# Amazon Linux 2023: remove package and unused dependencies
sudo dnf remove -y tree
sudo dnf autoremove -y
```
```bash
# Ubuntu: remove package, purge config files, and clean unused dependencies
sudo apt remove -y tree
sudo apt purge -y nginx
sudo apt autoremove -y
```

### Key Flags & AL2023 vs Ubuntu Differences

| Option / Concept | Amazon Linux 2023 (`dnf`) | Ubuntu (`apt`) |
|------------------|---------------------------|----------------|
| Package format | `.rpm` (managed below by `rpm`) | `.deb` (managed below by `dpkg`) |
| Legacy command | `yum` (symlinked to `dnf` on AL2023) | `apt-get` (script-friendly backend) |
| Auto-confirm flag | `-y` | `-y` |
| Delete configs too | Configs backed up as `.rpmsave` on remove | `apt purge` removes config files |
| Repo config path | `/etc/yum.repos.d/*.repo` | `/etc/apt/sources.list` & `/etc/apt/sources.list.d/` |

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Refresh Repositories and Patch the Server
1. Update the package index and apply available security/bugfix updates.
   ```bash
   # Amazon Linux 2023
   sudo dnf upgrade -y

   # Ubuntu
   sudo apt update && sudo apt upgrade -y
   ```
2. Expected output: Package list refreshes and either upgrades packages or prints `Nothing to do.` / `0 upgraded`.
3. **What it teaches:** Always refresh metadata and patch newly launched EC2 instances before installing application software.

### Exercise 2: Search, Inspect, and Install a Package (`nginx`)
1. Search for `nginx` and inspect its metadata without installing it yet.
   ```bash
   # Amazon Linux 2023
   dnf search nginx
   dnf info nginx

   # Ubuntu
   apt search nginx
   apt show nginx
   ```
2. Install `nginx` and verify the binary path.
   ```bash
   # Amazon Linux 2023
   sudo dnf install -y nginx && which nginx

   # Ubuntu
   sudo apt install -y nginx && which nginx
   ```
3. Expected output:
   ```text
   /usr/sbin/nginx
   ```
4. **What it teaches:** Inspecting package details and verifying installation paths after `dnf`/`apt` completes.

### Exercise 3: Verify Repositories and Installed Packages
1. Check which repositories are enabled and confirm `nginx` is recorded in the local package database.
   ```bash
   # Amazon Linux 2023
   dnf repolist
   rpm -q nginx

   # Ubuntu
   apt policy nginx
   dpkg -l | grep nginx
   ```
2. Expected output (AL2023 `rpm -q nginx` / Ubuntu `dpkg -l` format):
   ```text
   nginx-<version>.amzn2023.x86_64
   # or on Ubuntu:
   ii  nginx    <version>    amd64    small, powerful, scalable web/proxy server
   ```
3. **What it teaches:** Querying the lower-level package database (`rpm` / `dpkg`) to audit installed software versions.

### Exercise 4: Clean Removal & AWS Cleanup
1. Remove `nginx` and unused dependencies installed during this lab.
   ```bash
   # Amazon Linux 2023
   sudo dnf remove -y nginx
   sudo dnf autoremove -y

   # Ubuntu
   sudo apt purge -y nginx
   sudo apt autoremove -y
   ```
2. If you launched a temporary EC2 instance solely for this practice, terminate or stop it in the **AWS EC2 Console** (or run `aws ec2 terminate-instances` from your local CLI) so you do not incur unexpected charges.

---

## 6. Real-World DevOps Usage
- **EC2 User Data bootstrapping:** Launch templates run `dnf install -y docker` or `apt-get install -y nginx` on first boot to auto-configure web servers and agents.
- **Dockerfiles:** Container builds rely on `apt-get update && apt-get install -y --no-install-recommends <pkg> && rm -rf /var/lib/apt/lists/*` to keep images small.
- **Configuration management (Ansible):** Playbooks use the `ansible.builtin.dnf` or `ansible.builtin.apt` modules to ensure tools like `git`, `curl`, and `jenkins` exist idempotently across fleets.
- **Third-party repos:** Installing Docker Engine, AWS CLI, or Jenkins requires adding the vendor's GPG key and `.repo` / `.list` file before running `install`.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `E: Unable to locate package <pkg>` (Ubuntu) | Local `apt` cache is empty or stale on a fresh EC2 instance | Run `sudo apt update` first, then retry `sudo apt install <pkg>` |
| `No match for argument: <pkg>` (AL2023) | Package name differs on RHEL/AL2023 or needs an extra repo | Search with `dnf search <keyword>` to find the exact package name |
| `Could not get lock /var/lib/dpkg/lock-frontend` (Ubuntu) | Unattended upgrades or another `apt` process is running | Wait 30–60 seconds and check with `ps aux \| grep apt`; never delete lock files blindly |
| `Curl error (6): Couldn't resolve host` / timeout | EC2 instance lacks outbound internet/NAT/DNS or security group egress | Check VPC route table (IGW/NAT Gateway), outbound security group rules, and DNS |
| `GPG check failed` / `NO_PUBKEY` | Missing or expired repository signing key | Import the official vendor GPG key over HTTPS before installing |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `apt update` and `apt upgrade`?
   A: `apt update` only downloads the latest list of available packages and versions from repositories; `apt upgrade` actually downloads and installs the newer versions of currently installed packages.

2. Q: Why do we use `dnf` or `apt` instead of `rpm` or `dpkg` directly?
   A: `rpm` and `dpkg` install single local package files without resolving dependencies. `dnf` and `apt` fetch packages from remote repos and automatically install all required dependencies.

3. Q: What is the difference between `apt remove` and `apt purge`?
   A: `apt remove` uninstalls the software binaries while keeping `/etc` configuration files; `apt purge` removes both the software and its configuration files.

**Intermediate:**
4. Q: You launch a fresh Ubuntu EC2 instance, run `sudo apt install -y nginx` in a User Data script, and it fails with `Unable to locate package nginx`. Why, and how do you fix it?
   A: Fresh cloud images ship with an empty local `apt` package cache. Adding `sudo apt-get update -y` before `apt-get install -y nginx` populates the package index so `apt` can locate `nginx`.

5. Q: How do you install software on EC2 that is not included in the default Amazon Linux 2023 or Ubuntu repositories (such as Docker CE or Jenkins)?
   A: Download and trust the vendor's GPG public key, add their official repository definition under `/etc/yum.repos.d/` (AL2023) or `/etc/apt/sources.list.d/` (Ubuntu), refresh metadata, and install via `dnf` or `apt`.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `dnf` (AL2023) | Modern RPM package manager (`yum` is symlinked to it) |
| `apt` (Ubuntu) | High-level DEB package manager (run `apt update` first) |
| Repository | Remote package server configured in `/etc/yum.repos.d/` or `/etc/apt/sources.list.d/` |
| GPG Verification | Cryptographic check confirming packages are authentic and untampered |
| `autoremove` | Cleans up orphaned dependencies no longer needed by any package |

**Must-remember commands:**
```bash
sudo dnf upgrade -y                        # Update all packages on Amazon Linux 2023
sudo apt update && sudo apt upgrade -y     # Refresh index and upgrade packages on Ubuntu
sudo dnf install -y nginx                  # Install a package on Amazon Linux 2023
sudo apt install -y nginx                  # Install a package on Ubuntu
sudo apt purge -y nginx && sudo apt autoremove -y   # Remove package, configs, and unused deps
```

---
*Topic 06 of 20 | Linux Fundamentals for DevOps*
