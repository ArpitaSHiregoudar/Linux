# Disk and Storage Management

> Learn how Linux sees disks, formats filesystems, mounts storage, and attaches persistent AWS EBS volumes to EC2 instances.

---

## 1. Introduction

- Every physical or virtual disk attached to a Linux server starts as raw, unformatted space called a **block device** (stored under `/dev/`, like `/dev/nvme1n1` or `/dev/xvdf`).
- Before storing files, a disk is usually divided into **partitions** (optional on cloud volumes), formatted with a **filesystem** (`ext4` or `xfs`), and **mounted** to a folder (mount point) in the Linux directory tree.
- Unlike Windows (`C:\`, `D:\`), Linux has a single root directory (`/`), and extra disks appear as regular folders (e.g., `/mnt/data` or `/var/lib/docker`).
- On AWS EC2, virtual hard drives are called **EBS (Elastic Block Store)** volumes and survive instance stops/reboots.

**Real-World Analogy:** Think of a raw disk as an empty plot of land, partitioning as drawing property boundaries, formatting (`mkfs`) as pouring a concrete foundation, and mounting as putting a street address sign (`/data`) on it so people can use it.

---

## 2. Why Is It Needed?

- **Prevent full-disk outages:** A full root disk (`/`) crashes databases, stops Docker containers, and breaks SSH/logging — monitoring with `df` and `du` catches it early.
- **Persist data across EC2 lifecycles:** Separating application data onto a dedicated EBS volume lets you detach, snapshot, or move data to a new EC2 instance without losing anything.
- **Scale storage independently:** Instead of recreating an EC2 instance when storage fills up, you can attach an extra EBS volume or expand an existing one with zero downtime.
- **Isolate I/O and permissions:** Keeping logs, Docker images, or database files on separate mounted volumes prevents noisy logs from filling up the OS root filesystem.

---

## 3. How It Works

1. **Block Device Detection:** The Linux kernel detects an attached disk (such as a new AWS EBS volume) and exposes it under `/dev/` (e.g., `/dev/nvme1n1` on modern EC2 Nitro instances or `/dev/xvdf` on older Xen instances).
2. **Partitioning (Optional for EBS):** Tools like `fdisk` split a disk into partitions (e.g., `/dev/nvme1n1p1`), or you can format the whole raw disk directly.
3. **Filesystem Creation (`mkfs`):** Formats the partition or disk with a filesystem structure (`ext4` or `xfs`) and assigns it a unique **UUID**.
4. **Mounting (`mount`):** Attaches the formatted filesystem to an empty directory (mount point) so Linux can read/write files on it.
5. **Persistence (`/etc/fstab`):** Manual mounts disappear after a reboot; adding the UUID entry to `/etc/fstab` tells Linux to auto-mount the disk on boot.

```
[AWS EBS Volume] ──(Attach in AWS)──> [/dev/nvme1n1] ──(mkfs.ext4 / mkfs.xfs)──> [Formatted Filesystem + UUID]
                                                                                          │
                                                                             (mount & /etc/fstab)
                                                                                          ▼
                                                                               [/mnt/app-data directory]
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `lsblk` | Lists all block devices, sizes, and mount points | No |
| `blkid` | Shows filesystem type and UUID of disks/partitions | Yes |
| `df -h` | Shows free/used disk space on mounted filesystems | No |
| `du -sh` | Shows disk space used by specific files or folders | No (unless restricted paths) |
| `fdisk` | Creates or inspects disk partitions (MBR/GPT) | Yes |
| `mkfs` | Formats a disk or partition with a filesystem | Yes |
| `mount` / `umount` | Attaches or detaches a filesystem to/from a directory | Yes |
| `mount -a` | Tests and mounts all entries listed in `/etc/fstab` | Yes |

### Inspecting Disks & Space (`lsblk`, `df`, `du`)

```bash
# List all attached disks, partitions, filesystems, and UUIDs
lsblk -f
```
Expected output (realistic format on EC2 Nitro):
```text
NAME          FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1
├─nvme0n1p1   xfs          /     1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d    5.8G    27% /
└─nvme0n1p128 vfat         FAT16 7A8B-9C0D                              9.1M     9% /boot/efi
nvme1n1
```

```bash
# Check available disk space in human-readable units
df -hT
```
Expected output:
```text
Filesystem      Type      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  xfs       8.0G  2.2G  5.8G  28% /
tmpfs           tmpfs     480M     0  480M   0% /dev/shm
```

```bash
# Find which subdirectories inside /var/log are taking the most space
sudo du -sh /var/log/* | sort -hr | head -n 5
```
Expected output:
```text
120M    /var/log/journal
14M     /var/log/audit
4.2M    /var/log/amazon
```

**Key Flags:**
- `lsblk -f`: Displays filesystem type (`FSTYPE`), `UUID`, and `MOUNTPOINTS`.
- `df -hT`: `-h` = human-readable (`G`/`M`), `-T` = show filesystem type (`ext4`, `xfs`).
- `du -sh`: `-s` = summary total for each argument, `-h` = human-readable sizes.

### Partitioning, Formatting & Mounting (`fdisk`, `mkfs`, `mount`)

> ⚠️ **WARNING:** `fdisk` and `mkfs` modify or erase all data on the target device. Always verify the exact device name with `lsblk` before running them!

```bash
# Inspect partition table of a specific disk (read-only)
sudo fdisk -l /dev/nvme1n1
```
Expected output:
```text
Disk /dev/nvme1n1: 10 GiB, 10737418240 bytes, 20971520 sectors
Disk model: Amazon Elastic Block Store
Units: sectors of 1 * 512 = 512 bytes
```

```bash
# Format a disk/partition with ext4 (or use mkfs.xfs for XFS)
sudo mkfs.ext4 /dev/nvme1n1

# Mount the formatted disk to an existing empty directory
sudo mount /dev/nvme1n1 /mnt/data
```

**Amazon Linux 2023 vs Ubuntu Differences:**
- **Default root filesystem:** Amazon Linux 2023 uses **XFS** (`mkfs.xfs` available by default); Ubuntu EC2 AMIs use **ext4** (`mkfs.ext4` available by default, and `xfsprogs` can be installed via `sudo apt install xfsprogs` if XFS is needed).
- **Device naming on AWS EC2:** Modern Nitro instances (`t3`, `m5`, `c5`) name EBS volumes `/dev/nvme0n1`, `/dev/nvme1n1` regardless of the AWS Console device name (like `/dev/sdf`). Older Xen instances (`t2.micro`) use `/dev/xvda`, `/dev/xvdf`.

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Check Current Disk Usage and Locate Large Folders
1. View all attached disks and current filesystem usage:
   ```bash
   lsblk
   df -hT
   ```
   Expected output:
   ```text
   NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
   nvme0n1       259:0    0   8G  0 disk
   ├─nvme0n1p1   259:1    0   8G  0 part /
   └─nvme0n1p128 259:2    0  10M  0 part /boot/efi
   ```
2. Find the top 5 largest directories under `/var`:
   ```bash
   sudo du -sh /var/* 2>/dev/null | sort -hr | head -n 5
   ```
   **What this teaches:** Distinguishing between block devices (`lsblk`), filesystem-level free space (`df`), and directory-level disk consumption (`du`).

---

### Exercise 2: Create, Partition (Optional), Format, and Mount a New EBS Volume
1. **In AWS Console:** Go to **EC2 → Volumes → Create volume** (`gp3`, `2 GiB`, **in the exact same Availability Zone** as your EC2 instance). Select the volume → **Actions → Attach volume** → pick your EC2 instance and set device `/dev/sdf`.
2. Verify the new disk appears on your EC2 server:
   ```bash
   lsblk -f
   ```
   Expected output (note `nvme1n1` has no `FSTYPE` or `MOUNTPOINTS` yet):
   ```text
   NAME        FSTYPE FSVER LABEL UUID MOUNTPOINTS
   nvme0n1
   ├─nvme0n1p1 xfs          /     ...  /
   ...
   nvme1n1
   ```
   *(On `t2.micro`, this may appear as `xvdf` instead of `nvme1n1`. Adjust the device name in the commands below accordingly.)*
3. *(Optional partitioning step)* Create a single Linux partition using `fdisk`:
   > ⚠️ **WARNING:** Double-check you are targeting the new empty disk (`/dev/nvme1n1`), never your OS disk (`/dev/nvme0n1`).
   ```bash
   sudo fdisk /dev/nvme1n1
   ```
   Press: `n` (new partition) → `p` (primary) → `1` → `Enter` (default first sector) → `Enter` (default last sector) → `w` (write changes and exit).
   Verify the partition `/dev/nvme1n1p1` now exists:
   ```bash
   lsblk
   ```
4. Format the new partition with `ext4` (works on both AL2023 and Ubuntu):
   ```bash
   sudo mkfs.ext4 /dev/nvme1n1p1
   ```
   Expected output:
   ```text
   mke2fs 1.46.5 (30-Dec-2021)
   Creating filesystem with 524027 4k blocks and 131072 inodes
   ...
   Writing superblocks and filesystem accounting information: done
   ```
5. Create a mount point, mount the partition, and test writing a file:
   ```bash
   sudo mkdir -p /mnt/ebs-data
   sudo mount /dev/nvme1n1p1 /mnt/ebs-data
   df -hT /mnt/ebs-data
   echo "Persistent EC2 data" | sudo tee /mnt/ebs-data/hello.txt
   ```
   **What this teaches:** The full lifecycle of taking raw AWS EBS storage from unformatted block device to usable Linux directory.

---

### Exercise 3: Configure Auto-Mount Across Reboots with `/etc/fstab`
1. Find the **UUID** of your new partition (always use UUID instead of `/dev/nvme1n1p1`, because NVMe device numbers can change on reboot):
   ```bash
   sudo blkid /dev/nvme1n1p1
   ```
   Expected output:
   ```text
   /dev/nvme1n1p1: UUID="e4a1b2c3-d4e5-6789-0abc-def123456789" BLOCK_SIZE="4096" TYPE="ext4"
   ```
2. Back up `/etc/fstab` before editing:
   ```bash
   sudo cp /etc/fstab /etc/fstab.bak
   ```
3. Append your volume to `/etc/fstab` using `nofail` (crucial in AWS so a detached volume never prevents your EC2 from booting):
   ```bash
   # Replace the UUID below with your actual UUID from blkid
   echo 'UUID=e4a1b2c3-d4e5-6789-0abc-def123456789  /mnt/ebs-data  ext4  defaults,nofail  0  2' | sudo tee -a /etc/fstab
   ```
4. **Always test `/etc/fstab` before rebooting** using `umount` and `mount -a`:
   ```bash
   sudo umount /mnt/ebs-data
   sudo mount -a
   df -h /mnt/ebs-data
   ```
   If `sudo mount -a` returns no errors and `df -h` shows `/mnt/ebs-data` mounted, it is safe to reboot (`sudo reboot`) and verify `/mnt/ebs-data/hello.txt` is still there.
   **What this teaches:** Safe `/etc/fstab` configuration with UUIDs and `nofail` to avoid EC2 boot failures.

---

### Cleanup (Avoid AWS Charges)
1. Unmount the volume and remove the `/etc/fstab` entry on EC2:
   ```bash
   sudo umount /mnt/ebs-data
   sudo cp /etc/fstab.bak /etc/fstab
   ```
2. **In AWS Console:** Go to **EC2 → Volumes** → select your `2 GiB` test volume → **Actions → Detach volume** → once state is `available`, select **Actions → Delete volume**.

---

## 6. Real-World DevOps Usage

- **Docker & Container Storage:** Production servers mount a dedicated high-IOPS EBS volume at `/var/lib/docker` so container images and overlay layers never fill up the OS root disk (`/`).
- **Jenkins / CI Runners:** Build workspaces (`/var/lib/jenkins`) are placed on separate EBS volumes so artifacts and caches can be resized or snapshotted independently of the OS.
- **Nginx & Log Management:** When Nginx or application logs spike, DevOps engineers immediately run `df -h` and `du -sh /var/log/*` to pinpoint the bloated log file before the server stops accepting requests.
- **Ansible Automation:** Teams automate partitioning, `mkfs`, and `/etc/fstab` entries across fleets using Ansible's `filesystem` and `mount` modules (`ansible.posix.mount`) for repeatable server provisioning.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `mount: /mnt/data: wrong fs type, bad option, bad superblock` | The disk/partition has not been formatted yet, or wrong filesystem type specified | Run `lsblk -f` to check `FSTYPE`; format an empty disk with `sudo mkfs.ext4 /dev/nvme1n1` |
| `umount: /mnt/data: target is busy` | A shell or process (like Nginx or `cd /mnt/data`) is currently using files inside the mount point | `cd ~` out of the folder, or find the process with `sudo lsof +f -- /mnt/data` and stop it before unmounting |
| EC2 fails SSH/boot after editing `/etc/fstab` | Syntax error in `/etc/fstab` or missing volume without `nofail` | Always test with `sudo mount -a` before rebooting; always add `nofail` to non-root EBS entries |
| `No space left on device` even though `df -h` shows free GBs | **Inodes are 100% full** (millions of tiny files exhausted available file entries) | Run `df -i` to verify `IUse%` is 100%, then find and delete directories with huge counts of tiny files |
| New EBS volume not visible in AWS Attach menu for EC2 | EBS volume was created in a different Availability Zone (e.g., `us-east-1b` vs `us-east-1a`) | Snapshot the volume and create a new volume from that snapshot in the EC2 instance's AZ |

---

## 8. Interview Questions

**Beginner:**
1. **Q: What is the difference between `df` and `du`?**
   **A:** `df` (disk free) reports overall free and used space on mounted **filesystems**, while `du` (disk usage) calculates how much space specific **files and directories** consume.

2. **Q: Why should you use a `UUID` instead of `/dev/nvme1n1` in `/etc/fstab`?**
   **A:** Device names like `/dev/nvme1n1` can change order across reboots or hardware changes; a `UUID` uniquely identifies the formatted filesystem and never changes.

3. **Q: Why do you format a disk with `mkfs` before mounting it?**
   **A:** A raw EBS volume has no directory structure or metadata; `mkfs` creates the filesystem (`ext4` or `xfs`) so Linux can organize, track, and read/write files.

**Intermediate:**
4. **Q: An application throws `No space left on device`, but `df -h` shows 40% disk space free. What is happening and how do you check?**
   **A:** The filesystem likely ran out of **inodes** (too many small files, such as stuck session/queue files) or a deleted file is still held open by a running process. Run `df -i` to check inode usage and `sudo lsof +L1` to find deleted-but-open files.

5. **Q: You mounted an EBS volume manually and rebooted the EC2 instance, and now the folder is empty. Why?**
   **A:** Manual `mount` commands do not survive reboots; the mount entry must be added to `/etc/fstab` (preferably with `UUID` and `defaults,nofail`), and your files are still safely on the unmounted EBS volume.

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| Block device (`/dev/nvme*` / `/dev/xvd*`) | Raw unformatted virtual disk attached to Linux |
| `lsblk` / `blkid` | Inspect attached disks, partitions, and filesystem UUIDs |
| `df -h` vs `du -sh` | `df` = filesystem space left; `du` = folder/file size used |
| `mkfs.ext4` / `mkfs.xfs` | Formats a disk/partition (erases existing data) |
| `mount` & `/etc/fstab` | Attaches filesystem to a directory; `/etc/fstab` persists across reboots |
| `nofail` in `/etc/fstab` | Prevents EC2 boot failure if a secondary EBS volume is missing |

**Must-remember commands:**
```bash
lsblk -f                   # View disks, partitions, filesystems, and UUIDs
df -hT                     # Check mounted disk space and filesystem types
du -sh /var/*              # Check folder sizes to find what fills a disk
sudo mkfs.ext4 /dev/nvme1n1 # Format a new disk with ext4 (destructive!)
sudo mount -a              # Safely test /etc/fstab before rebooting
```

---
*Topic 11 of 20 | Linux Fundamentals for DevOps*
