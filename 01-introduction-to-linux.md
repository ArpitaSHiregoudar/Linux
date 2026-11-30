# Introduction to Linux

> Understand what Linux is, how the kernel and OS work together, why it powers the cloud, and how to navigate an AWS EC2 terminal.

---

## 1. Introduction

- **Linux** is an open-source, Unix-like operating system kernel created by Linus Torvalds in 1991.
- **Kernel vs. OS:** The **kernel** is the core program managing hardware (CPU, memory, disk, network), while a **Linux distribution (distro)** bundles the kernel with system utilities, package managers, and tools to form a complete OS.
- **Distributions:** Common cloud distros include **Amazon Linux 2023 (AL2023)** (RPM/DNF-based, AWS-optimized) and **Ubuntu** (DEB/APT-based, widely used across DevOps).
- **CLI-first:** Cloud servers run without a GUI to save resources; administrators manage everything via a terminal shell (usually `bash`).

> 💡 **Analogy:** Think of a car—the **kernel** is the engine doing the mechanical work, while the **OS distribution** is the steering wheel, dashboard, and pedals that let you actually drive it.

---

## 2. Why Is It Needed?

- **Cost & Licensing:** Linux is free and open-source, eliminating per-server OS licensing costs when scaling to hundreds of EC2 instances.
- **Stability & Uptime:** Linux servers run for months or years without requiring reboots for routine configuration changes.
- **Resource Efficiency:** Running headless (no desktop GUI) leaves almost all CPU and RAM for production workloads like containers and web servers.
- **Automation-Friendly:** Text-based configuration files and native shell scripting make provisioning with CI/CD, Terraform, and Ansible seamless.

---

## 3. How It Works

1. **Hardware Layer:** Physical or virtualized EC2 resources (vCPU, RAM, EBS storage, network interface).
2. **Linux Kernel:** Allocates hardware resources, schedules processes, enforces permissions, and handles system calls.
3. **Shell (`bash`):** Interprets the commands you type over SSH and sends requests to the kernel.
4. **User Space & Tools:** Utilities (`ls`, `cat`, `dnf`/`apt`) and server apps (Nginx, Docker) run on top of the kernel.

```
+---------------------------------------------------+
|   User Space: Shell (bash), CLI Tools, Docker     |
+---------------------------------------------------+
|   Linux Kernel: CPU, Memory, Disk, Network Mgmt   |
+---------------------------------------------------+
|   Hardware / AWS EC2 Hypervisor (Nitro System)    |
+---------------------------------------------------+
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `whoami` | Prints the current logged-in username | No |
| `uname -a` | Displays kernel version and system architecture | No |
| `cat /etc/os-release` | Shows Linux distribution name and version | No |
| `pwd` | Prints the current working directory path | No |
| `ls -la` | Lists all files including hidden ones with details | No |
| `cd <dir>` | Changes the current working directory | No |
| `clear` | Clears the terminal screen | No |

### Inspect System & Identity

```bash
# Check current user, kernel info, and OS distribution
whoami
uname -a
cat /etc/os-release
```

Expected output format (Amazon Linux 2023):
```text
ec2-user
Linux ip-<private-ip>.<region>.compute.internal 6.1.<patch>-<build>.amzn2023.x86_64 #1 SMP ... x86_64 GNU/Linux
NAME="Amazon Linux"
VERSION="2023"
ID="amzn"
...
```

Expected output format (Ubuntu):
```text
ubuntu
Linux ip-<private-ip> 6.8.<patch>-aws #... SMP ... x86_64 GNU/Linux
PRETTY_NAME="Ubuntu 24.04 LTS"
NAME="Ubuntu"
ID=ubuntu
...
```

### Navigate the Filesystem

```bash
# Print current directory, list contents, and navigate
pwd
ls -la
cd /var/log
pwd
```

Expected output format:
```text
/home/ec2-user
total 12
drwx------. 3 ec2-user ec2-user  74 <Month> <Day> <Time> .
drwxr-xr-x. 3 root     root      22 <Month> <Day> <Time> ..
-rw-------. 1 ec2-user ec2-user ... .bash_history
...
/var/log
```

**Key Flags & Distro Differences:**

| Flag / Difference | Details |
|-------------------|---------|
| `uname -r` | Prints only the kernel release version |
| `ls -l` | Long listing format (permissions, owner, size, timestamp) |
| `ls -a` | Includes hidden files starting with `.` (e.g., `.ssh`, `.bashrc`) |
| `ls -lh` | Human-readable file sizes (`K`, `M`, `G`) |
| `cd ~` or `cd` | Jumps directly back to your home directory |
| `cd ..` | Moves one directory level up |
| **AL2023 vs. Ubuntu** | Default SSH user is `ec2-user` on AL2023 and `ubuntu` on Ubuntu; package managers are `dnf` (AL2023) vs. `apt` (Ubuntu) |

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Verify Your Cloud Server Identity
1. Run `whoami` and `hostname` to confirm which user and private EC2 host you are logged into.
```bash
whoami
hostname
```
Expected output format:
```text
ec2-user
ip-<private-ip>.<region>.compute.internal
```
*Teaches:* How EC2 assigns default non-root users and private DNS hostnames.

### Exercise 2: Compare Kernel vs. Distribution Info
1. Print the kernel version, then inspect `/etc/os-release` to see the distro layer built around it.
```bash
uname -r
grep -E "^(NAME|VERSION)=" /etc/os-release
```
Expected output format:
```text
6.1.<patch>.amzn2023.x86_64
NAME="Amazon Linux"
VERSION="2023"
```
*Teaches:* Separating the Linux kernel version (`uname -r`) from the OS distribution metadata.

### Exercise 3: Navigate Standard Linux Directories
1. Move to the root directory `/`, list its folders, visit `/etc` (configs), and return home.
```bash
cd /
ls
cd /etc
pwd
cd ~
pwd
```
Expected output format:
```text
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
/etc
/home/ec2-user
```
*Teaches:* Absolute paths (`/etc`), root directory layout, and returning to `$HOME` (`~`).

### Exercise 4: Inspect Hidden Files in Your Home Directory
1. List all hidden files and verify your SSH authorized keys directory exists.
```bash
ls -la ~
ls -la ~/.ssh
```
Expected output format:
```text
total 8
drwx------. 2 ec2-user ec2-user 29 <Month> <Day> <Time> .
drwx------. 3 ec2-user ec2-user 74 <Month> <Day> <Time> ..
-rw-------. 1 ec2-user ec2-user ... authorized_keys
```
*Teaches:* How hidden dotfiles work and where EC2 stores your SSH public key (`~/.ssh/authorized_keys`).

### Cleanup (Avoid AWS Charges)
1. Exit the SSH session cleanly when finished:
```bash
exit
```
2. In the **AWS EC2 Console**, stop or terminate your test instance if you no longer need it (`t2.micro`/`t3.micro` instances incur hourly charges once Free Tier limits are exceeded).

---

## 6. Real-World DevOps Usage

- **Web & App Hosting:** Production servers run **Nginx**, **Apache**, or backend APIs on Ubuntu or Amazon Linux EC2 instances behind load balancers.
- **Containerization:** **Docker** and **Kubernetes** nodes rely directly on Linux kernel features (namespaces and cgroups) to isolate containers.
- **CI/CD Runners:** **Jenkins** agents and **GitHub Actions** self-hosted runners execute builds, tests, and deployments on headless Linux VMs.
- **Configuration Management:** **Ansible** connects over SSH (just like you did) to configure hundreds of Linux servers simultaneously.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `Permission denied (publickey)` | Wrong username (`ec2-user` vs `ubuntu`) or wrong `.pem` key file | Use `ec2-user` for AL2023, `ubuntu` for Ubuntu, and verify the key pair matches the instance |
| `Connection timed out` on SSH | EC2 Security Group blocks port `22` or instance has no public IP | Add an Inbound Rule for TCP port `22` from **My IP** in the EC2 Security Group |
| `UNPROTECTED PRIVATE KEY FILE` (Windows/WSL) | `.pem` file permissions are too open | On PowerShell/Windows, restrict file inheritance to your user; on Linux/WSL run `chmod 400 your-key.pem` |
| `cd: /some/dir: No such file or directory` | Typo in path or missing leading `/` for an absolute path | Check spelling with `ls` and verify whether you meant `/path` (absolute) or `./path` (relative) |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between the Linux kernel and a Linux distribution?
   A: The kernel is the core component managing hardware, processes, and memory; a distribution packages that kernel with system utilities, libraries, and a package manager (like `dnf` or `apt`) to create a usable OS.

2. Q: Why do cloud providers and DevOps teams prefer Linux over GUI-based operating systems?
   A: Linux is open-source (no licensing fees), lightweight without a GUI, highly stable, and built around CLI automation and SSH management.

3. Q: What is the default SSH username for Amazon Linux 2023 vs. Ubuntu on AWS EC2?
   A: `ec2-user` for Amazon Linux 2023 and `ubuntu` for Ubuntu.

**Intermediate:**
4. Q: You SSH into a new EC2 instance to debug an application, and the engineer before you didn't document the OS. How do you quickly check the distro, kernel, and current path?
   A: Run `cat /etc/os-release` for the distribution, `uname -a` for the kernel and architecture, and `pwd` / `whoami` to confirm your location and user.

5. Q: Why does `ls` not show `.ssh` or `.bashrc` by default, and how do you view them?
   A: Files and directories starting with a dot (`.`) are hidden by convention in Linux; use `ls -a` or `ls -la` to display them.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| Linux Kernel | Core bridge between hardware and software |
| Linux Distro | Kernel + user-space tools + package manager (e.g., AL2023, Ubuntu) |
| Amazon Linux 2023 | AWS-optimized distro; default user `ec2-user`, uses `dnf` |
| Ubuntu | Popular Debian-based distro; default user `ubuntu`, uses `apt` |
| Shell (`bash`) | Command-line interpreter used to control Linux over SSH |

**Must-remember commands:**
```bash
whoami                  # Check current logged-in user
uname -a                # View kernel version and architecture
cat /etc/os-release     # Check Linux distribution details
pwd                     # Print current directory path
ls -la                  # List all files including hidden ones
cd /path/to/dir         # Change directory
```

---
*Topic 01 of 20 | Linux Fundamentals for DevOps*
