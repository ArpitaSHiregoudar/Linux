# Linux Boot Process: From Power Button to Running Server

The Linux boot process is the step-by-step chain of events that wakes up a powered-off machine, loads the operating system kernel into memory, and starts all system services until a login prompt or application is ready.

---

## What is it?

When you press the power button on a physical server or launch a cloud virtual machine (like an AWS EC2 instance), the CPU has no operating system in RAM yet—it does not even know what Linux is. The **Linux boot process** is the handoff sequence that takes the machine from raw, uninitialized hardware to a multi-user Linux system running your web servers, databases, and containers.

### Real-World Analogy

Think of booting a Linux server like **opening a restaurant for the day**:

1. **BIOS / UEFI (Electricity & Safety Check):** Before anyone can cook, the manager flips the main breaker, checks that the ovens and refrigerators work, and unlocks the kitchen door.
2. **Bootloader / GRUB (Opening Checklist & Menu):** The manager reads the opening binder to decide which kitchen setup (kernel version) to run today and hands the keys to the head chef.
3. **Linux Kernel + initramfs (Head Chef & Prep Kit):** The head chef walks in with a small starter kit (`initramfs`) containing essential tools needed to open the walk-in freezer (mount the root filesystem).
4. **systemd / init (Kitchen Shift Manager):** Once the main kitchen is open, the head chef hands over daily operations to the shift manager (`systemd`), who calls in the line cooks, turns on the POS system, and starts all stations in the right order.
5. **systemd Targets (Operating Mode):** Is the restaurant opening for normal dinner service (`multi-user.target`), full dining room with visual menus (`graphical.target`), or maintenance-only repairs (`rescue.target`)?

### Key Technical Terms

- **BIOS (Basic Input/Output System):** Legacy motherboard firmware that initializes hardware and boots from disks partitioned with MBR (Master Boot Record).
- **UEFI (Unified Extensible Firmware Interface):** Modern firmware replacement for BIOS that supports larger disks (GPT), faster boot times, and **Secure Boot**.
- **Bootloader (GRUB 2):** *GRand Unified Bootloader*—the small program loaded by firmware that presents the boot menu and loads the Linux kernel into memory.
- **Kernel (`vmlinuz`):** The core of the Linux OS that manages CPU, memory, hardware drivers, and processes.
- **initramfs (Initial RAM Filesystem):** A tiny temporary root filesystem loaded into RAM alongside the kernel. It holds storage, RAID, LVM, and encryption drivers needed to mount the real `/` (root) filesystem.
- **systemd (PID 1):** The modern Linux init system and service manager. It is the very first user-space process started by the kernel and starts all other services.
- **systemd Target:** A logical group of services representing a system state (for example, `multi-user.target` for a CLI server or `rescue.target` for single-user repair).

---

## Why is it needed?

Computers cannot load a huge, complex operating system directly from disk in a single step because early CPU firmware only understands basic hardware initialization, not Linux filesystems like `ext4`, `xfs`, LVM volumes, or encrypted EBS disks.

Linux administrators and DevOps engineers rely on understanding the boot process to:

- **Recover unbootable servers:** Fix broken `/etc/fstab` entries, corrupted filesystems, or bad kernel updates without rebuilding from scratch.
- **Boot into rescue or single-user mode:** Reset lost root passwords or repair misconfigured services when normal SSH login is impossible.
- **Tune kernel and boot parameters:** Pass boot flags via GRUB (such as disabling IPv6, enabling cgroups for containers, or configuring serial consoles for cloud VMs).
- **Manage kernel upgrades safely:** Keep fallback kernels in GRUB so a server can roll back immediately if a new kernel panics.
- **Debug slow boots:** Identify which service or disk mount is delaying startup in auto-scaling cloud environments.

---

## How does it work?

The Linux boot sequence follows six clear stages, where each stage initializes the next and hands over control:

```mermaid
flowchart TD
    A["1. Power On and POST (BIOS or UEFI)"] --> B["2. Bootloader Stage (GRUB 2)"]
    B --> C["3. Linux Kernel Loaded into RAM"]
    C --> D["4. initramfs Mounts Real Root Filesystem"]
    D --> E["5. systemd Starts as PID 1"]
    E --> F["6. Default Target Reached (multi-user or graphical)"]
```

### Step-by-Step Breakdown

1. **Power-On & Firmware (`BIOS` / `UEFI`):**
   - The CPU runs firmware stored on the motherboard (or virtualized firmware in AWS Nitro/KVM).
   - **POST (Power-On Self-Test)** verifies CPU, RAM, and storage devices.
   - **BIOS** reads the first 512-byte sector (**MBR**) of the boot disk to find the bootloader. **UEFI** reads the **EFI System Partition (ESP)** formatted as FAT32 (mounted at `/boot/efi`) and runs a signed `.efi` binary such as `grubx64.efi`.

2. **Bootloader (`GRUB 2`):**
   - GRUB reads its configuration file (`grub.cfg`), displays a brief menu of available Linux kernels, and waits for a short timeout (typically 5 seconds).
   - You can press `e` at this menu to temporarily edit kernel parameters (crucial for troubleshooting).
   - GRUB loads the compressed kernel (`vmlinuz`) and the `initramfs` image into memory, then passes control to the kernel.

3. **Kernel Initialization:**
   - The kernel decompresses itself in memory, detects hardware, sets up memory management, and initializes core drivers.
   - Because the real root disk might live on LVM, RAID, NVMe, or LUKS encryption, the kernel mounts `initramfs` as a temporary root filesystem first.

4. **`initramfs` & Mounting the Real `/` Filesystem:**
   - `initramfs` loads the exact block-device and filesystem drivers (`ext4`, `xfs`, `nvme`, `dm-mod`) needed to locate the real root device specified by `root=UUID=...` on the kernel command line.
   - Once the real `/` filesystem is mounted read-only (and checked if needed), the kernel switches root (`switch_root`) to the real disk and starts `/sbin/init` (which is a symlink to `/lib/systemd/systemd`).

5. **`systemd` Initialization (PID 1):**
   - `systemd` becomes **PID 1** (parent of all user-space processes).
   - It reads `/etc/fstab` to mount remaining partitions (`/boot`, `/var`, `/home`, swap), starts logging (`systemd-journald`), configures networking, and launches services in parallel based on unit dependencies.

6. **Reaching the Target & Login Prompt:**
   - `systemd` brings the system to `default.target`—usually `multi-user.target` on servers (no GUI, networking and SSH active) or `graphical.target` on desktops.
   - On cloud instances (AWS EC2, GCP, Azure), `cloud-init` runs during this stage to fetch metadata, inject SSH keys, and execute user-data scripts.
   - Finally, `agetty` presents a console login prompt and `sshd` accepts remote connections.

---

## Important Concepts

### 1. BIOS vs. UEFI

| Feature | Legacy BIOS | Modern UEFI |
| :--- | :--- | :--- |
| **Partition Table** | MBR (Master Boot Record) | GPT (GUID Partition Table) |
| **Max Disk Size** | 2 TB | Over 9 ZB (practically unlimited) |
| **Boot Location** | First 512 bytes of disk (MBR) | EFI System Partition (`/boot/efi`) |
| **Security** | No built-in verification | Supports **Secure Boot** (signed bootloaders/kernels) |
| **GRUB Config (RHEL/Rocky)** | `/boot/grub2/grub.cfg` | `/boot/efi/EFI/rocky/grub.cfg` (or `/boot/grub2/grub.cfg` in RHEL 9+) |

### 2. GRUB 2 Configuration Flow

Never edit `grub.cfg` directly—package updates overwrite it. Instead, edit `/etc/default/grub` and regenerate `grub.cfg`:

```text
/etc/default/grub  +  /etc/grub.d/*  ──(regenerate tool)──►  grub.cfg
```

Common parameters in `/etc/default/grub`:
- `GRUB_TIMEOUT=5`: Seconds to wait before booting the default entry.
- `GRUB_DEFAULT=0` or `saved`: Which menu entry boots automatically.
- `GRUB_CMDLINE_LINUX="..."`: Kernel boot arguments (e.g., `console=ttyS0,115200n8`, `quiet`, `rd.break`).

### 3. systemd Targets (Replacing Legacy Runlevels)

Legacy SysVinit used numbered runlevels (`0`–`6`). `systemd` replaces them with descriptive **targets**:

| systemd Target | Legacy Runlevel | Meaning & Use Case |
| :--- | :---: | :--- |
| `poweroff.target` | `0` | Shuts down and powers off the system |
| `rescue.target` | `1` | Single-user mode: mounts local filesystems, minimal services, root shell |
| `multi-user.target` | `3` | Standard production server mode (networking + CLI, no GUI) |
| `graphical.target` | `5` | Multi-user mode plus desktop graphical interface |
| `reboot.target` | `6` | Reboots the system |
| `emergency.target` | — | Minimalist emergency shell: only `/` mounted read-only, no services |

### 4. Rescue Mode vs. Emergency Mode vs. `rd.break`

- **`rescue.target` (Single-user mode):** Mounts `/etc/fstab` filesystems, starts basic system initialization, and drops to a root maintenance shell. Requires the root password (if set).
- **`emergency.target`:** Skips mounting most `/etc/fstab` entries and mounts `/` read-only. Use this when a broken `/etc/fstab` stops `rescue.target` from even starting.
- **`rd.break` / `init=/bin/bash`:** Breaks into the boot process *before* `systemd` starts. Used via the GRUB menu when the root password is lost and you cannot authenticate to `rescue.target`.

---

## Practical Linux Commands

### 1. Inspecting Boot Time and Bottlenecks (`systemd-analyze`)

`systemd-analyze` measures how long firmware, bootloader, kernel, `initramfs`, and user-space services took to boot.
- **Permissions:** Normal user (no `sudo` needed).
- **Distro support:** Identical on Ubuntu/Debian and RHEL/Rocky Linux.

```bash
systemd-analyze
```

**Expected Output:**
```text
Startup finished in 1.245s (kernel) + 2.810s (initrd) + 8.432s (userspace) = 12.487s
multi-user.target reached after 8.410s in userspace.
```
*What this means:* The kernel took ~1.2s, `initramfs` took ~2.8s, and `systemd` user-space services took ~8.4s to reach `multi-user.target`.

To find the slowest services during boot:

```bash
systemd-analyze blame | head -n 5
```

**Expected Output:**
```text
4.112s cloud-init.service
2.305s NetworkManager-wait-online.service
1.044s docker.service
 512ms systemd-udev-settle.service
 310ms sshd.service
```
*What this means:* Services are listed slowest-first so you can pinpoint what delays server readiness.

---

### 2. Viewing Boot Logs (`journalctl -b`)

`journalctl` queries the systemd journal. `-b` restricts logs to a specific boot (`-b` or `-b 0` = current boot, `-b -1` = previous boot).
- **Permissions:** Normal user in `systemd-journal`/`adm` group for basic view; `sudo` recommended for full system/kernel logs.
- **Distro support:** Identical on Ubuntu/Debian and RHEL/Rocky Linux.

```bash
sudo journalctl -b -p err
```
- `-b`: Current boot only.
- `-p err`: Filter by priority `err` (errors and higher severity).

**Expected Output:**
```text
Nov 26 10:14:02 web-01 systemd[1]: Failed to mount /mnt/data.
Nov 26 10:14:02 web-01 systemd[1]: Dependency failed for Local File Systems.
Nov 26 10:14:03 web-01 kernel: EXT4-fs (nvme1n1): VFS: Can't find ext4 filesystem
```
*What this means:* During the current boot, `/mnt/data` failed to mount because `/dev/nvme1n1` did not contain a valid ext4 filesystem.

---

### 3. Viewing Kernel Boot Parameters and Messages

Check the exact kernel arguments passed by GRUB during the current boot:
- **Permissions:** Normal user.

```bash
cat /proc/cmdline
```

**Expected Output:**
```text
BOOT_IMAGE=/vmlinuz-5.14.0-427.el9.x86_64 root=/dev/mapper/rl-root ro crashkernel=1G-4G:192M resume=/dev/mapper/rl-swap rd.lvm.lv=rl/root console=ttyS0,115200n8
```
*What this means:* Shows the booted kernel image, root device, read-only initial mount (`ro`), LVM volume, and serial console settings.

Inspect kernel hardware/driver messages from boot:
- **Permissions:** `sudo` required on modern hardened kernels (`kernel.dmesg_restrict=1`).

```bash
sudo dmesg -T | head -n 6
```
- `-T`: Prints human-readable timestamps instead of seconds since boot.

---

### 4. Managing systemd Targets (`systemctl`)

Check or change the default boot target, or switch targets live:
- **Permissions:** Normal user to view; `sudo` required to change.
- **Distro support:** Identical on Ubuntu/Debian and RHEL/Rocky Linux.

```bash
systemctl get-default
```

**Expected Output:**
```text
multi-user.target
```

Set the default boot target to CLI server mode (`multi-user.target`):

```bash
sudo systemctl set-default multi-user.target
```

Switch immediately into rescue mode (requires local console or serial console—**will drop SSH**):

```bash
sudo systemctl isolate rescue.target
```

---

### 5. Updating GRUB Configuration (Distro Differences)

After editing `/etc/default/grub`, regenerate `grub.cfg` using the command for your distribution:
- **Permissions:** `sudo` / root required.

**On Ubuntu / Debian:**

```bash
sudo update-grub
```

**Expected Output:**
```text
Sourcing file `/etc/default/grub'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-45-generic
Found initrd image: /boot/initrd.img-6.8.0-45-generic
done
```

**On RHEL 9 / Rocky Linux 9 (Unified GRUB path for BIOS & UEFI):**

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

*(Note: On older RHEL 7 / CentOS 7 / RHEL 8 UEFI systems, the target file may be `/boot/efi/EFI/redhat/grub.cfg` or `/boot/efi/EFI/rocky/grub.cfg`. Always verify whether `/boot/efi/EFI/<distro>/grub.cfg` is a small stub pointing to `/boot/grub2/grub.cfg` before overwriting.)*

**Expected Output:**
```text
Generating grub configuration file ...
Adding boot menu entry for UEFI Firmware Settings ...
done
```

---

### 6. Rebuilding `initramfs` (When Storage Drivers Change)

If you migrate hardware, add NVMe/RAID drivers, or fix a corrupted `initramfs` image:
- **Permissions:** `sudo` / root required.

**On Ubuntu / Debian:**

```bash
sudo update-initramfs -u -k all
```
- `-u`: Update existing initramfs.
- `-k all`: Apply to all installed kernels (or specify a version like `6.8.0-45-generic`).

**On RHEL / Rocky Linux:**

```bash
sudo dracut --force
```
- `--force`: Overwrites the existing `initramfs` image for the currently running kernel.

---

## Real-World DevOps Use Cases

### Use Case 1: Recovering an Unbootable AWS EC2 Instance (Bad `/etc/fstab`)

**Scenario:** An engineer adds an EBS volume to `/etc/fstab` on an EC2 instance without `nofail`, reboots the instance, and SSH never comes back. Instance status checks fail (`1/2 checks passed`).

**How boot knowledge solves it:**
1. **Quickest check (EC2 Serial Console):** If enabled on Nitro instances, open the **EC2 Serial Console** in the AWS Console. You will immediately see `systemd` hanging at `emergency.target` (`Give root password for maintenance`) because `/etc/fstab` failed to mount the missing disk.
2. **EBS Detach & Attach (Standard AWS Rescue Pattern):**
   - Stop the broken EC2 instance.
   - Detach its root EBS volume and attach it as a secondary volume (e.g., `/dev/xvdf`) to a healthy **rescue EC2 instance** in the same Availability Zone.
   - Mount it temporarily (`sudo mount -o nouuid /dev/xvdf1 /mnt/rescue` for XFS on RHEL/Rocky, or `sudo mount /dev/xvdf1 /mnt/rescue` on Ubuntu).
   - Fix `/mnt/rescue/etc/fstab` (add `nofail` or fix the UUID), unmount (`sudo umount /mnt/rescue`), detach, reattach to the original instance as `/dev/sda1` or `/dev/xvda`, and start the instance.

### Use Case 2: Golden AMI & Cloud Kernel Tuning via GRUB

**Scenario:** A DevOps team builds Golden AMIs with Packer for Kubernetes worker nodes and high-throughput Kafka brokers on AWS.

**How boot knowledge solves it:**
- During Packer image builds, engineers configure `/etc/default/grub` to pass production kernel parameters such as:
  - `console=ttyS0,115200n8`: Ensures boot messages go to the EC2 Serial Console and system logs (`aws ec2 get-console-output`).
  - `nvme_core.io_timeout=4294967295` (on older Linux kernels): Prevents EBS NVMe drives from timing out prematurely during transient storage spikes.
  - `systemd.unified_cgroup_hierarchy=1`: Enforces cgroups v2 for container runtimes.
- Running `update-grub` (Ubuntu) or `grub2-mkconfig` (RHEL/Rocky) bakes these parameters into every booted node automatically.

---

## Troubleshooting

### Problem 1: Server Drops to Emergency Mode After Editing `/etc/fstab`

- **Why it happens:** A typo in a UUID, wrong filesystem type, or an unavailable network/EBS volume blocks `local-fs.target`.
- **How to investigate:**
  - Look at the console output or run `journalctl -xb` inside the emergency shell.
  - Run `blkid` and compare actual UUIDs with `/etc/fstab`.
- **How to fix safely:**
  1. Remount `/` as read-write:
     ```bash
     mount -o remount,rw /
     ```
  2. Edit `/etc/fstab`, fix the entry (and add `nofail` for non-root data disks), then test **before rebooting**:
     ```bash
     mount -a
     ```
  3. If `mount -a` returns no errors, run `systemctl default` or `reboot`.

---

### Problem 2: Forgotten Root Password (`rd.break` vs. `init=/bin/bash`)

*(Requires physical console, hypervisor console like VMware/Proxmox, or AWS EC2 Serial Console.)*

- **Why it happens:** Local root password is lost and `sudo` access via SSH is unavailable.
- **How to fix on RHEL / Rocky Linux (`rd.break`):**
  1. Reboot and press `e` on the GRUB menu entry.
  2. Find the line starting with `linux` (or `linuxefi`), go to the end of that line, and append `rd.break`. Remove `rhgb` or `quiet` if you want visible logs.
  3. Press `Ctrl+x` to boot into the `initramfs` shell.
  4. Remount `/sysroot` read-write and chroot into it:
     ```bash
     mount -o remount,rw /sysroot
     chroot /sysroot
     passwd root
     touch /.autorelabel
     exit
     exit
     ```
     *(Crucial: `touch /.autorelabel` ensures SELinux relabels `/etc/shadow` on next boot; without it, SELinux will block login even with the right password.)*

- **How to fix on Ubuntu / Debian (`init=/bin/bash`):**
  1. Reboot and hold `Shift` (BIOS) or press `Esc` (UEFI) to show GRUB, then press `e`.
  2. On the `linux` line, replace `ro quiet splash` with `rw init=/bin/bash`.
  3. Press `Ctrl+x` to boot directly into a root shell.
  4. Run `passwd root`, sync disks, and reboot:
     ```bash
     passwd root
     sync
     exec /sbin/init
     ```

---

### Problem 3: Stuck at `grub>` or `grub rescue>` Prompt

- **Why it happens:** `/boot` partition was deleted/corrupted, a disk was cloned without reinstalling GRUB, or `grub.cfg` is missing.
- **How to investigate:** At `grub rescue>`, run `ls` to list partitions (e.g., `(hd0,gpt1) (hd0,gpt2)`), then check which one holds `/boot` or `/grub2` using `ls (hd0,gpt2)/`.
- **How to fix safely:**
  - Boot from a Linux Live ISO (or rescue instance), mount the root and `/boot` (plus `/boot/efi` if UEFI) partitions, `chroot` into the system, and reinstall GRUB (`grub-install` on Ubuntu / `grub2-install` on BIOS RHEL, or reinstall `grub2-efi-*` + `shim-*` packages on UEFI RHEL) followed by regenerating `grub.cfg`.

---

### Problem 4: Kernel Panic After a System Update

- **Why it happens:** A newly installed kernel failed to generate a complete `initramfs` (often because `/boot` ran out of disk space).
- **How to fix safely:**
  1. Reboot and select the **previous working kernel** from the GRUB menu.
  2. Once booted, check `/boot` disk usage (`df -h /boot`).
  3. Clean up old unused kernels using the package manager (`sudo apt autoremove` on Ubuntu, `sudo dnf remove --oldinstallonly` on RHEL/Rocky) rather than manually deleting files in `/boot`.
  4. Reinstall or regenerate `initramfs` for the broken kernel (`update-initramfs` or `dracut`) and verify `grub.cfg`.

---

## Best Practices

1. **Always test `/etc/fstab` with `mount -a` before rebooting:** Never assume an `/etc/fstab` edit works until `mount -a` succeeds cleanly. Always add `nofail` (and `x-systemd.device-timeout=10s`) to non-critical data mounts so a missing disk never bricks server startup.
2. **Keep at least 2–3 fallback kernels:** Never set `installonly_limit=1` on RHEL/Rocky or purge all older kernels on Ubuntu. Having a known-good backup kernel in GRUB saves hours during bad upgrades.
3. **Never delete files inside `/boot` manually:** Always remove old kernels through `apt` or `dnf` so GRUB entries and `initramfs` files stay in sync.
4. **Password-protect GRUB on physical or exposed consoles:** Anyone with console access can pass `init=/bin/bash` or `rd.break` unless GRUB editing is locked behind a hashed GRUB password (`grub-mkpasswd-pbkdf2` / `grub2-setpassword`) and BIOS/UEFI firmware passwords.
5. **Keep Secure Boot enabled where supported:** UEFI Secure Boot prevents unsigned kernel modules and rootkits from loading before the OS starts.
6. **Enable Serial Console logging in the cloud:** Configure `console=ttyS0,115200n8` in GRUB on cloud VMs so you can always read boot failures from cloud console logs.

---

## Interview Preparation

### Q1. Walk me through what happens from powering on a Linux server to getting a login prompt.
**Answer:**
1. **BIOS/UEFI** runs POST to verify hardware and locates the bootloader (via MBR for BIOS, or the `/boot/efi` ESP partition for UEFI).
2. **GRUB 2** reads `grub.cfg` and loads the selected Linux kernel (`vmlinuz`) and `initramfs` into memory.
3. The **Linux Kernel** initializes hardware/memory and mounts `initramfs` temporarily to load storage/filesystem drivers.
4. `initramfs` locates and mounts the real root (`/`) filesystem and hands off to `/sbin/init` (**systemd**, PID 1).
5. **systemd** mounts filesystems in `/etc/fstab`, starts services in parallel, and reaches `default.target` (such as `multi-user.target`), presenting the login prompt and starting `sshd`.

---

### Q2. What is `initramfs`, and why can't the kernel just mount `/` directly?
**Answer:**
`initramfs` is a compressed temporary root filesystem loaded into RAM at boot. The kernel is kept small and does not compile every storage, RAID, LVM, NVMe, or LUKS encryption driver directly into the core binary. `initramfs` holds the kernel modules and helper tools needed to unlock and mount the real `/` filesystem before switching over to it.

---

### Q3. What is the difference between `rescue.target` and `emergency.target`?
**Answer:**
- `rescue.target` (single-user mode) attempts to mount all filesystems in `/etc/fstab` and starts basic system initialization before giving a root shell.
- `emergency.target` skips `/etc/fstab` mounts, mounts only `/` as read-only, and launches a bare root shell. You use `emergency.target` when a broken `/etc/fstab` or corrupted filesystem prevents `rescue.target` from booting.

---

### Q4. Scenario: You added a new EBS volume to `/etc/fstab` on an AWS EC2 instance, rebooted, and now SSH times out. How do you fix it?
**Answer:**
I would first check the **EC2 Serial Console** or **Get System Log** in AWS to confirm it is stuck in emergency mode due to `/etc/fstab`. Next, I would stop the instance, detach its root EBS volume, and attach it to a healthy rescue EC2 instance in the same Availability Zone. I would mount the broken root partition on the rescue instance, fix or comment out the bad line in `/etc/fstab` (and add `nofail`), unmount it, reattach it back to the original instance as the root volume, and start the instance.

---

### Q5. Scenario: You forgot the root password on a local RHEL/Rocky Linux VM. How do you reset it without reinstalling the OS?
**Answer:**
Reboot the VM, press `e` in GRUB to edit the boot entry, and append `rd.break` to the end of the `linux` line, then press `Ctrl+x`. Once at the `switch_root` prompt, remount `/sysroot` as read-write (`mount -o remount,rw /sysroot`), run `chroot /sysroot`, reset the password with `passwd root`, create `touch /.autorelabel` so SELinux updates the `/etc/shadow` context on reboot, and exit twice to reboot normally.

---

## Quick Revision

### Key Takeaways

- **Sequence:** `BIOS/UEFI` → `GRUB 2` → `Kernel` → `initramfs` → `systemd (PID 1)` → `Target`.
- **Never edit `grub.cfg` manually:** Edit `/etc/default/grub`, then run `update-grub` (Ubuntu/Debian) or `grub2-mkconfig -o /boot/grub2/grub.cfg` (RHEL 9/Rocky 9).
- **Root recovery:** Use `rd.break` + `touch /.autorelabel` on RHEL/Rocky; use `rw init=/bin/bash` on Ubuntu/Debian.
- **Always run `mount -a`** after editing `/etc/fstab`, and use `nofail` on secondary/data disks.

### Command Cheat Sheet

| Task | Command (Universal / Distro-Specific) | Permissions |
| :--- | :--- | :--- |
| Check total boot time | `systemd-analyze` | Normal user |
| Find slowest boot services | `systemd-analyze blame` | Normal user |
| View boot errors | `sudo journalctl -b -p err` | `sudo` |
| View kernel boot arguments | `cat /proc/cmdline` | Normal user |
| Check default boot target | `systemctl get-default` | Normal user |
| Set default boot to CLI | `sudo systemctl set-default multi-user.target` | `sudo` |
| Update GRUB (Ubuntu/Debian) | `sudo update-grub` | `sudo` |
| Update GRUB (RHEL 9 / Rocky 9) | `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` | `sudo` |
| Rebuild initramfs (Ubuntu/Debian) | `sudo update-initramfs -u -k all` | `sudo` |
| Rebuild initramfs (RHEL/Rocky) | `sudo dracut --force` | `sudo` |
| Test `/etc/fstab` safely | `sudo mount -a` | `sudo` |
