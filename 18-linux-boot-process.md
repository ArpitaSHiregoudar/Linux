# Linux Boot Process
> Step-by-step journey of how an AWS EC2 Linux server powers on, loads the kernel, starts `systemd`, and runs `cloud-init` until SSH is ready.

---

## 1. Introduction
- **Booting** is the sequence of steps a computer or cloud VM executes from power-on until the OS is ready for user login.
- On AWS EC2, there is no physical power button — the Nitro/Xen hypervisor initializes virtual firmware, loads the bootloader, and hands off to Linux.
- Key stages: **Firmware (BIOS/UEFI) → Bootloader (GRUB2) → Kernel + `initramfs` → `systemd` (PID 1) → Target & `cloud-init`**.
- **Analogy:** Think of booting like opening a restaurant: unlock the building (BIOS/UEFI), check the opening checklist (GRUB), turn on the main power & kitchen equipment (Kernel), call in the staff by department (`systemd` targets), and set up daily specials (`cloud-init`).

---

## 2. Why Is It Needed?
- **Hardware-to-OS handoff:** Hardware only runs low-level firmware; a structured boot chain safely loads drivers, mounts root storage (EBS), and starts user space.
- **Recovery when instances fail to boot:** Knowing where boot stops (GRUB vs kernel vs `/etc/fstab` vs `sshd`) lets you fix unreachable EC2 instances using EC2 Serial Console or volume attachment.
- **Cloud automation at first boot:** AWS EC2 relies on `cloud-init` during boot to inject SSH keys, configure hostnames, mount volumes, and run User Data scripts.
- **Faster autoscaling:** Analyzing boot time (`systemd-analyze`) helps DevOps teams trim slow services so Auto Scaling instances become healthy faster.

---

## 3. How It Works
1. **BIOS / UEFI (Virtual Firmware):** EC2 hypervisor runs virtual BIOS/UEFI, checks virtual hardware, and locates the boot disk's MBR or EFI System Partition (ESP).
2. **Bootloader (GRUB2):** Reads `/boot/grub2/grub.cfg` (AL2023) or `/boot/grub/grub.cfg` (Ubuntu), displays/selects the Linux kernel, and passes boot parameters (like `root=UUID=...`).
3. **Linux Kernel + `initramfs`:** The compressed kernel (`vmlinuz`) loads into RAM, unpacks `initramfs` (temporary root filesystem with EBS/NVMe drivers), mounts the real root `/` filesystem, and launches PID 1 (`/sbin/init` → `systemd`).
4. **`systemd` & Targets:** `systemd` reads the default target (`multi-user.target` on servers) and starts required services in parallel (networking, logging, `sshd`).
5. **`cloud-init`:** Runs across boot stages on EC2 to fetch instance metadata (`169.254.169.254`), set up `ec2-user`/`ubuntu` SSH keys, and execute EC2 User Data scripts.

```
[EC2 Start / BIOS or UEFI]
           │
           ▼
    [GRUB2 Bootloader]  ──► selects vmlinuz + initramfs
           │
           ▼
 [Kernel + initramfs]   ──► loads NVMe/EBS drivers, mounts /
           │
           ▼
   [systemd (PID 1)]    ──► reaches multi-user.target
           │
           ▼
[cloud-init + sshd]     ──► User Data runs, SSH ready
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `systemd-analyze` | Shows total boot time split by kernel, initrd, and userspace | No |
| `systemd-analyze blame` | Lists services sorted by startup time | No |
| `systemctl get-default` | Shows the default boot target | No |
| `systemctl list-units --type=target` | Lists currently active systemd targets | No |
| `journalctl -b` | Displays logs from the current boot | Yes (or `adm`/`systemd-journal` group) |
| `dmesg -T` | Prints kernel ring buffer messages with human-readable timestamps | Yes |
| `cloud-init status --long` | Shows EC2 `cloud-init` boot stage status and errors | No |
| `lsblk -f` | Shows block devices, filesystems, and UUIDs used at boot | No |

### Boot Timing & Target Inspection
```bash
# Check overall boot time breakdown
systemd-analyze

# Find the top 5 slowest services during boot
systemd-analyze blame | head -n 5

# View the default boot target
systemctl get-default
```
Expected output (format varies by instance type):
```
Startup finished in 1.842s (kernel) + 2.415s (initrd) + 8.120s (userspace) = 12.377s
multi-user.target reached after 8.095s in userspace.

3.210s cloud-init.service
1.450s snapd.service
...

multi-user.target
```

### Kernel, Boot Logs & Cloud-Init Inspection
```bash
# Show only error-level logs from the current boot
sudo journalctl -b -p err

# Check first 10 lines of kernel boot messages
sudo dmesg -T | head -n 10

# Check cloud-init completion status on EC2
cloud-init status --long
```
Expected output:
```
-- Boot a1b2c3d4e5f6... --
... (error lines if any, or "-- No entries --")

[Mon Dec  1 00:10:02 2026] Linux version ...
...

status: done
extended_status: done
boot_status_code: enabled-by-generator
last_update: ...
```

**Key flags & OS differences:**
- **`journalctl -b -1`**: View logs from the *previous* boot (requires persistent journal enabled; helpful after a reboot).
- **`systemd-analyze critical-chain`**: Shows the slowest dependency chain delaying boot.
- **Amazon Linux 2023 vs Ubuntu:**
  - **GRUB config path:** `/boot/grub2/grub.cfg` on AL2023 vs `/boot/grub/grub.cfg` on Ubuntu.
  - **Regenerate GRUB:** `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` (or `sudo grubby`) on AL2023 vs `sudo update-grub` on Ubuntu.
  - **Default user & cloud-init logs:** Both write `cloud-init` logs to `/var/log/cloud-init.log` and `/var/log/cloud-init-output.log`.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Measure Your EC2 Boot Time
1. Inspect how long the kernel, `initramfs`, and `systemd` userspace took to boot:
   ```bash
   systemd-analyze
   systemd-analyze blame | head -n 10
   ```
2. Check the dependency chain for the default target:
   ```bash
   systemd-analyze critical-chain
   ```
3. Expected output:
   ```
   multi-user.target @8.095s
   └─cloud-final.service @6.102s +1.992s
     └─network-online.target @6.098s
   ```
   **What this teaches:** How to identify which service slows down EC2 startup.

### Exercise 2: Inspect Bootloader (GRUB) & Kernel Files
1. List the kernel and `initramfs` files inside `/boot`:
   ```bash
   ls -lh /boot/
   ```
2. View GRUB defaults (do not edit yet):
   ```bash
   cat /etc/default/grub
   ```
3. Check the kernel command-line parameters passed at the last boot:
   ```bash
   cat /proc/cmdline
   ```
4. Expected output:
   ```
   BOOT_IMAGE=(hd0,gpt1)/boot/vmlinuz-... root=UUID=... ro console=ttyS0,115200n8 ...
   ```
   **What this teaches:** How GRUB passes `root=UUID=...` and serial console (`ttyS0`) settings to the kernel on EC2.

### Exercise 3: Trace `systemd` Targets & Boot Logs
1. Verify the active default target and list loaded targets:
   ```bash
   systemctl get-default
   systemctl list-units --type=target --state=active
   ```
2. Review kernel boot messages and service errors from the current boot:
   ```bash
   sudo dmesg -T | grep -iE "nvme|ena|ext4|xfs" | head -n 10
   sudo journalctl -b -p warning..err --no-pager | head -n 15
   ```
   **What this teaches:** How the kernel detects EC2 NVMe EBS volumes and ENA networking before `systemd` brings up user space.

### Exercise 4: Inspect `cloud-init` & Verify `/etc/fstab` Safely
1. Check `cloud-init` status and User Data execution logs:
   ```bash
   cloud-init status --long
   sudo tail -n 20 /var/log/cloud-init-output.log
   ```
2. Inspect `/etc/fstab` and validate mounts without rebooting (prevents boot lockouts after editing):
   ```bash
   cat /etc/fstab
   lsblk -f
   sudo mount -a
   ```
3. Expected output: `sudo mount -a` returns no output and exit code `0` if all `/etc/fstab` entries are valid.
   **What this teaches:** How `cloud-init` configures EC2 on boot and how `sudo mount -a` catches `/etc/fstab` typos before a reboot bricks the instance.

### Cleanup (Avoid AWS Charges)
- If you launched a temporary EC2 instance solely for these exercises, **terminate** it from the AWS Console or AWS CLI (`aws ec2 terminate-instances --instance-ids <id>`) once finished.
- No permanent system files were modified in these exercises.

---

## 6. Real-World DevOps Usage
- **Automated server provisioning (`cloud-init` + Terraform):** Terraform passes EC2 `user_data` scripts that `cloud-init` runs at boot to install Docker, Nginx, or Jenkins agents automatically.
- **Golden AMI optimization (Packer):** DevOps engineers inspect `systemd-analyze blame` when building AMIs with Packer to disable unused services (e.g., `snapd` or `bluetooth`) and cut Auto Scaling launch time.
- **Zero-downtime recovery & debugging:** When an EC2 instance fails 1/2 or 2/2 status checks after a kernel update or `/etc/fstab` change, engineers use **EC2 Serial Console** or detach the EBS root volume to fix GRUB or `/etc/fstab` on a rescue instance.
- **Ensuring service startup order (Ansible / systemd):** Production unit files for Nginx, Docker, or app workers specify `After=network-online.target` so apps do not fail at boot before networking is ready.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| EC2 hangs in boot / drops to emergency mode (`Give root password for maintenance`) | Broken UUID, typo, or missing disk in `/etc/fstab` | Use EC2 Serial Console (or attach root EBS to a rescue EC2), fix `/etc/fstab` or add `nofail`, and verify with `sudo mount -a` |
| `Kernel panic - not syncing: VFS: Unable to mount root fs` | Missing/corrupt `initramfs`, wrong `root=` UUID in GRUB, or missing NVMe/ENA driver | Detach EBS root volume, attach to rescue EC2, `chroot` into it, rebuild `initramfs` (`dracut -f` on AL2023 / `update-initramfs -u` on Ubuntu), and update GRUB |
| Instance boots but SSH refuses connection (`2/2` checks fail or `sshd` down) | `sshd` failed to start, firewall blocked port 22, or wrong permissions on `~/.ssh` | Check `sudo journalctl -u sshd -b` via EC2 Instance Connect / SSM Session Manager / Serial Console; check `sudo systemctl status sshd` |
| User Data script did not run or failed silently | Syntax error in script, wrong shebang (`#!/bin/bash`), or instance rebooted (User Data runs once by default) | Check `/var/log/cloud-init-output.log` and `/var/log/cloud-init.log`; fix script and test cleanly on a new instance |
| Server boots without network or GUI hangs boot | Default target changed to `graphical.target` or slow/missing network mount | Reset target: `sudo systemctl set-default multi-user.target`; check slow units with `systemd-analyze blame` |

> ⚠️ **Warning:** Never run `sudo reboot` after editing `/etc/fstab` or `/etc/default/grub` without first validating with `sudo mount -a` (for fstab) and double-checking GRUB config syntax — a mistake will lock you out of SSH.

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the correct order of the Linux boot process?
   A: BIOS/UEFI → Bootloader (GRUB2) → Linux Kernel + `initramfs` → `systemd` (PID 1) → Target services (plus `cloud-init` on cloud VMs).

2. Q: Why does Linux need `initramfs` during boot?
   A: The kernel needs storage and filesystem drivers (like NVMe/EBS or LVM) to mount the real `/` root filesystem; `initramfs` provides a temporary in-memory filesystem containing those drivers.

3. Q: What is PID 1 on modern Linux distributions like Ubuntu and Amazon Linux 2023?
   A: `systemd` (`/sbin/init` symlinks to `systemd`). It starts all system services, mounts filesystems, and manages targets.

**Intermediate:**
4. Q: You added a secondary EBS volume to `/etc/fstab` on an EC2 instance, rebooted, and now the instance fails status checks and you cannot SSH in. How do you fix it?
   A: Stop the instance, detach its root EBS volume, attach it to a healthy rescue EC2 instance in the same Availability Zone, mount it, fix or add `nofail` to the broken line in `<mountpoint>/etc/fstab`, unmount, reattach to the original instance, and start it (or fix it directly via EC2 Serial Console if enabled).

5. Q: How do you find out which service is slowing down an EC2 instance's boot time?
   A: Run `systemd-analyze` for total boot breakdown, `systemd-analyze blame` to list services sorted by startup duration, and `systemd-analyze critical-chain` to see the blocking dependency chain.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| BIOS / UEFI | Virtual firmware on EC2 that locates the boot disk and starts GRUB2 |
| GRUB2 | Bootloader that selects the kernel (`vmlinuz`) and passes kernel parameters (`root=UUID=...`) |
| Kernel + `initramfs` | Loads hardware/EBS drivers, mounts real `/`, and starts PID 1 |
| `systemd` | PID 1 init system that boots services in parallel to reach `multi-user.target` |
| `cloud-init` | Runs on EC2 boot to configure SSH keys, metadata, and User Data scripts |
| `/etc/fstab` | Defines filesystems mounted at boot; always test edits with `sudo mount -a` |

**Must-remember commands:**
```bash
systemd-analyze              # Show kernel, initrd, and userspace boot time
systemd-analyze blame        # Identify slowest services during boot
systemctl get-default        # Check the default systemd boot target
journalctl -b -p err         # View boot errors from the current boot
cloud-init status --long     # Check EC2 cloud-init execution status
```

---
*Topic 18 of 20 | Linux Fundamentals for DevOps*
