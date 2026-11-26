# Disk and Storage Management in Linux: From Raw Hardware to Production Volumes

Learn how Linux turns raw physical and cloud disks into organized, mountable, and resizable storage for servers and production workloads.

## What is it?

**Disk and storage management** is the process of preparing, organizing, attaching, monitoring, and resizing storage drives so the Linux operating system and applications can safely read and write files.

### Real-World Analogy

Think of adding a new hard drive to a Linux server like buying an **empty plot of land** to store goods:

1. **Raw Disk (Block Device):** The empty plot of land itself—unusable until organized.
2. **Partitions:** Building fences to divide the land into separate lots (one lot for the house, one for the warehouse).
3. **File System (`ext4`, `xfs`):** Constructing shelving, aisles, and an address catalog inside a lot so items can be stored and found quickly.
4. **Mount Point:** Putting a street address sign (like `/data` or `/var/log`) on the front gate so anyone on the system knows how to walk in and use it.
5. **LVM (Logical Volume Manager):** Modular movable walls instead of permanent brick fences—you can expand the warehouse by pulling space from spare land without tearing down the building.
6. **Swap:** A temporary overflow parking lot next door used when your main garage (RAM) gets completely full.

### Key Technical Terms

- **Block Device:** A physical disk, SSD, or virtual cloud disk (such as an AWS EBS volume) that transfers data in fixed-size chunks called blocks. In Linux, block devices appear as files under `/dev/` (for example, `/dev/sda`, `/dev/nvme0n1`).
- **Partition:** A logical division of a block device (for example, `/dev/sda1` or `/dev/nvme0n1p1`). A single disk can hold multiple partitions for isolation.
- **File System:** The formatting structure (`ext4`, `xfs`) written onto a partition or volume that manages file names, directories, timestamps, permissions, and free blocks.
- **Mount Point:** An existing directory in the Linux directory tree (such as `/mnt/data`) where a file system is attached.
- **LVM (Logical Volume Manager):** A storage abstraction layer between disks and file systems that pools disks together and makes resizing volumes flexible.
- **Swap:** Dedicated disk space (either a partition or a file) that the kernel uses as overflow virtual memory when physical RAM is under pressure.

---

## Why is it needed?

You cannot simply plug a raw hard drive into a Linux server and immediately save files to it. Storage management solves critical operational problems:

- **Usability:** Raw disks have no concept of folders or filenames until partitioned and formatted with a file system.
- **Fault Isolation:** If `/var/log` fills up because a misbehaving app writes gigabytes of logs, keeping it on a separate partition or volume prevents the root (`/`) file system from filling up and crashing the entire OS.
- **Scalability Without Downtime:** Production databases and application servers routinely outgrow their initial disk sizes. Tools like LVM and online file system resizing let you expand storage while the server stays online.
- **Cloud Persistence:** In AWS EC2 and other cloud platforms, DevOps engineers regularly attach, detach, snapshot, and resize network-backed volumes (like EBS) and ensure they mount cleanly across reboots.

---

## How does it work?

Linux treats storage as a layered stack. Data flows from your application down through directories, file systems, optional logical volumes, partitions, and finally to the physical or virtual block device.

### Step-by-Step Storage Lifecycle

1. **Detection:** When you attach a disk (or an AWS EBS volume), the Linux kernel detects it and creates a device node in `/dev/` (e.g., `/dev/sdb` or `/dev/nvme1n1`).
2. **Partitioning (or LVM Initialization):** You create a partition table (GPT or MBR) and define partitions (e.g., `/dev/sdb1`), or hand the disk directly to LVM as a Physical Volume.
3. **LVM Pooling (Optional):** Physical Volumes (PVs) are combined into a Volume Group (VG), from which flexible Logical Volumes (LVs) are carved out.
4. **Formatting:** You write a file system (`ext4` or `xfs`) onto the partition or Logical Volume using `mkfs`.
5. **Mounting:** You attach that file system to an empty directory (`mount /dev/sdb1 /data`) so applications can read and write to `/data`.
6. **Persistence:** You add an entry using the volume's `UUID` into `/etc/fstab` so Linux automatically mounts it on every reboot.

```mermaid
flowchart TD
    A["Raw Block Device (/dev/sdb or /dev/nvme1n1)"] --> B{"Partitioning or LVM?"}
    B -->|"Standard Partition"| C["Partition (/dev/sdb1)"]
    B -->|"LVM Setup"| D["Physical Volume (PV) -> Volume Group (VG) -> Logical Volume (LV)"]
    C --> E["Format with File System (mkfs.ext4 / mkfs.xfs)"]
    D --> E
    E --> F["Mount to Directory (mount -> /data)"]
    F --> G["Persist Across Reboots (/etc/fstab via UUID)"]
```

---

## Important Concepts

### 1. Block Device Naming Conventions

| Device Type | Naming Pattern | Partition Example | Where You See It |
| :--- | :--- | :--- | :--- |
| SATA / SCSI / Classic Virtual | `/dev/sda`, `/dev/sdb` | `/dev/sda1`, `/dev/sdb1` | Bare-metal servers, VMware, VirtualBox |
| VirtIO Disks | `/dev/vda`, `/dev/vdb` | `/dev/vda1` | KVM, OpenStack, QEMU |
| Xen Virtual Disks | `/dev/xvda`, `/dev/xvdf` | `/dev/xvda1` | Older AWS EC2 instances |
| NVMe / Modern Cloud | `/dev/nvme0n1`, `/dev/nvme1n1` | `/dev/nvme0n1p1` | Modern AWS EC2 (Nitro-based instances) |

> **Note:** On modern AWS EC2 instances, even if you attach an EBS volume as `/dev/sdf` in the AWS console, Linux inside the VM exposes it as `/dev/nvme1n1` (or `/dev/nvme2n1`). Always verify with `lsblk` before running commands.

### 2. Partition Tables: MBR vs. GPT

| Feature | MBR (Master Boot Record) | GPT (GUID Partition Table) |
| :--- | :--- | :--- |
| **Maximum Disk Size** | 2 TB | > 2 TB (up to 9.4 ZB) |
| **Max Primary Partitions** | 4 (requires extended/logical workaround) | 128 primary partitions by default |
| **Boot Firmware** | Legacy BIOS | Modern UEFI (and BIOS via protective MBR) |
| **Recommendation** | Legacy systems only | **Standard for all modern servers & cloud disks** |

### 3. File Systems: `ext4` vs. `xfs`

| Feature | `ext4` | `xfs` |
| :--- | :--- | :--- |
| **Default Distro** | Ubuntu / Debian | RHEL / Rocky Linux / AlmaLinux / Amazon Linux |
| **Online Grow (Expand)** | Yes (`resize2fs`) | Yes (`xfs_growfs`) |
| **Shrink Support** | Yes (offline only, after `umount`) | **No** (XFS cannot be shrunk) |
| **Strengths** | General-purpose, reliable, flexible | High performance with large files, parallel I/O, huge volumes |

### 4. Mount Points and `/etc/fstab`

In Linux, every storage volume joins one unified directory tree starting at `/`. If you mount a new disk at `/data`, anything written inside `/data` is stored on that new disk rather than the root disk.

Temporary mounts disappear after a reboot unless recorded in `/etc/fstab`. Each line in `/etc/fstab` has **6 fields**:

```text
UUID=8f3c1e2a-9b4d-4c11-a123-456789abcdef   /data   xfs   defaults,nofail   0   2
```

1. **Device (`UUID=...`):** Unique filesystem ID (never use `/dev/sdb1`, which can change on reboot).
2. **Mount Point:** Target directory (`/data`).
3. **File System Type:** `ext4`, `xfs`, `swap`, etc.
4. **Mount Options:** `defaults` (rw, suid, dev, exec, auto, nouser, async) + `nofail` (prevents boot failure if an external disk is detached).
5. **Dump:** Legacy backup flag (almost always `0`).
6. **Fsck Pass:** Boot-time check order (`1` for root `/`, `2` for other disks, `0` to skip—XFS typically uses `0`).

### 5. LVM Basics (PV → VG → LV)

Standard partitions are rigid because they are tied to contiguous blocks on a single disk. **LVM** solves this with three building blocks:

- **Physical Volume (PV):** A raw disk or partition initialized for LVM (`pvcreate /dev/sdb`).
- **Volume Group (VG):** A storage pool created from one or more PVs (`vgcreate vg_data /dev/sdb /dev/sdc`).
- **Logical Volume (LV):** A virtual partition carved out of a VG (`lvcreate -L 20G -n lv_app vg_data`), appearing at `/dev/vg_data/lv_app`.

### 6. Swap Space

When physical RAM runs out, the kernel moves inactive memory pages to **swap** to prevent the **OOM (Out-of-Memory) Killer** from abruptly terminating critical processes.

- **Swap File:** Flexible and easy to resize without repartitioning (modern default on Ubuntu).
- **Swap Partition:** Dedicated partition formatted as swap (common in traditional RHEL/Rocky installs).
- **DevOps Note:** Swap is helpful on small servers, but **Kubernetes worker nodes** traditionally require swap disabled (`swapoff -a`) for predictable pod memory scheduling.

---

## Practical Linux Commands

> **Distro Compatibility Note:** Most inspection commands work identically on **Ubuntu/Debian** and **RHEL/Rocky Linux**. Differences mainly appear in default file systems (`ext4` vs `xfs`) and package installation (`apt` vs `dnf`).

### 1. Inspect Block Devices with `lsblk`

- **Permissions:** Normal user (some metadata like `UUID` may require `sudo` or reading udev cache).
- **Key Options:** `-f` (show file system type, label, UUID, mount point), `-p` (full `/dev/` paths).

```bash
lsblk -f
```

**Expected Output:**

```text
NAME        FSTYPE      LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1
├─nvme0n1p1 ext4        root  5d12a8b0-3f4c-4a91-9e12-112233445566   18.4G    36% /
└─nvme0n1p15 vfat       UEFI  A1B2-C3D4                             98.2M     6% /boot/efi
nvme1n1
```

**What it means:** `nvme0n1` is the OS disk with root (`/`) formatted as `ext4`. `nvme1n1` is an unpartitioned, unformatted second disk ready to be configured.

---

### 2. Create Partitions with `fdisk`

- **Permissions:** `sudo` / `root` required.
- **Key Options:** `-l` (list partition tables). Interactive commands inside `fdisk`: `g` (new GPT table), `n` (new partition), `p` (print layout), `t` (change partition type, e.g., Linux LVM), `w` (write changes and exit), `q` (quit without saving).

```bash
sudo fdisk -l /dev/nvme1n1
```

**Expected Output:**

```text
Disk /dev/nvme1n1: 50 GiB, 53687091200 bytes, 104857600 sectors
Disk model: Amazon Elastic Block Store
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
```

To create a single GPT partition interactively:

```bash
sudo fdisk /dev/nvme1n1
# Inside fdisk prompt:
# Command (m for help): g      <-- Create GPT partition table
# Command (m for help): n      <-- Create new partition (accept defaults for 1 full-disk partition)
# Command (m for help): w      <-- Write table to disk and exit
```

> **Note:** For automated scripts or disks over 2 TB in non-interactive pipelines, engineers often use `parted -s /dev/nvme1n1 mklabel gpt mkpart primary 0% 100%`.

---

### 3. Format Partitions with `mkfs` (`ext4` / `xfs`)

- **Permissions:** `sudo` / `root` required.
- **Warning:** `mkfs` erases existing data on the target device. Always double-check the device name.
- **Distro Difference:**
  - **Ubuntu/Debian:** `mkfs.ext4` is pre-installed; `mkfs.xfs` requires `sudo apt install xfsprogs`.
  - **RHEL/Rocky Linux:** Both `mkfs.xfs` (default) and `mkfs.ext4` are included in standard installs.

```bash
# Format as ext4 (common on Ubuntu/Debian)
sudo mkfs.ext4 /dev/nvme1n1p1

# OR format as xfs (default on RHEL/Rocky Linux)
sudo mkfs.xfs /dev/nvme1n1p1
```

**Expected Output (`mkfs.xfs`):**

```text
meta-data=/dev/nvme1n1p1         isize=512    agcount=4, agsize=3276736 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=13106944, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
```

**What it means:** The partition now has a valid XFS file system with 4 KB block size (`bsize=4096`) and metadata journaling (`internal log`).

---

### 4. Mount, Unmount, and Persist Storage (`mount`, `umount`, `blkid`, `/etc/fstab`)

- **Permissions:** `sudo` / `root` required for `mount`, `umount`, and editing `/etc/fstab`. `findmnt` and `blkid` (cached) can often run as a normal user, though `sudo blkid` gives fresh device probing.

```bash
sudo mkdir -p /data
sudo mount /dev/nvme1n1p1 /data
sudo blkid /dev/nvme1n1p1
```

**Expected Output (`blkid`):**

```text
/dev/nvme1n1p1: UUID="9c4e21a0-771b-4d8e-91c2-aa11bb22cc33" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="11223344-5566-7788-99aa-bbccddeeff00"
```

Add the entry to `/etc/fstab` and test it **before rebooting**:

```bash
# Add to /etc/fstab:
# UUID=9c4e21a0-771b-4d8e-91c2-aa11bb22cc33  /data  xfs  defaults,nofail  0  0

sudo findmnt --verify
sudo mount -a
```

To safely detach a mounted filesystem:

```bash
sudo umount /data
```

**What it means:** `findmnt --verify` checks `/etc/fstab` syntax, and `mount -a` mounts every unmounted entry in `/etc/fstab`. If `mount -a` succeeds silently, the server will mount `/data` cleanly on reboot.

---

### 5. Check File System Free Space with `df`

- **Permissions:** Normal user.
- **Key Options:** `-h` (human-readable GB/MB), `-T` (show file system type), `-i` (show inode usage instead of byte usage).

```bash
df -hT
```

**Expected Output:**

```text
Filesystem     Type      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1 ext4       29G   11G   18G  38% /
tmpfs          tmpfs     1.9G     0  1.9G   0% /dev/shm
/dev/nvme1n1p1 xfs        50G  390M   50G   1% /data
```

Check **inode exhaustion** (running out of file entries even when gigabytes are free):

```bash
df -i /
```

**Expected Output:**

```text
Filesystem       Inodes  IUsed    IFree IUse% Mounted on
/dev/nvme0n1p1  1966080 142310  1823770    8% /
```

**What it means:** `df` queries mounted file systems for total space, used space, available space, and percentage used (`Use%` or `IUse%`).

---

### 6. Find What Is Consuming Disk Space with `du`

- **Permissions:** Normal user for directories you own; `sudo` needed for system directories like `/var/log` or `/var/lib`.
- **Key Options:** `-s` (summary total for each argument), `-h` (human-readable), `--max-depth=1` (summarize one level deep).

```bash
sudo du -h --max-depth=1 /var/log
```

**Expected Output:**

```text
1.4G    /var/log/journal
320M    /var/log/nginx
12M     /var/log/apt
1.8G    /var/log
```

**What it means:** Unlike `df` (which reports filesystem capacity), `du` walks directories and sums actual file sizes—helping you pinpoint which folder is filling up the disk.

---

### 7. Manage Flexible Storage with LVM

- **Permissions:** `sudo` / `root` required.
- **Distro Difference:** Ensure `lvm2` is installed (`sudo apt install lvm2` on Ubuntu/Debian; `sudo dnf install lvm2` on RHEL/Rocky if missing).

```bash
# 1. Initialize Physical Volume
sudo pvcreate /dev/nvme1n1

# 2. Create Volume Group named vg_app
sudo vgcreate vg_app /dev/nvme1n1

# 3. Create a 20G Logical Volume named lv_data
sudo lvcreate -L 20G -n lv_data vg_app

# 4. Format and mount
sudo mkfs.xfs /dev/vg_app/lv_data
sudo mkdir -p /app
sudo mount /dev/vg_app/lv_data /app

# 5. Later: Extend LV by 10G AND resize the filesystem online (-r)
sudo lvextend -r -L +10G /dev/vg_app/lv_data
```

Inspect LVM layers concisely with:

```bash
sudo pvs
sudo vgs
sudo lvs
```

**Expected Output (`sudo lvs`):**

```text
  LV      VG     Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lv_data vg_app -wi-ao---- 30.00g
```

**What it means:** Passing `-r` (`--resizefs`) to `lvextend` automatically runs `resize2fs` (for `ext4`) or `xfs_growfs` (for `xfs`) in one safe step, avoiding the common mistake of extending the volume without extending the file system.

---

### 8. Configure and Check Swap Space

- **Permissions:** `swapon --show` and `free -h` run as a normal user; creating/enabling swap requires `sudo` / `root`.

```bash
free -h
swapon --show
```

**Expected Output (`swapon --show`):**

```text
NAME      TYPE SIZE USED PRIO
/swapfile file   2G   0B   -2
```

Create a 2 GB swap file safely:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
# Add to /etc/fstab for persistence:
# /swapfile  none  swap  sw  0  0
```

**What it means:** `chmod 600` ensures only `root` can read/write `/swapfile` (a critical security requirement because swap can contain sensitive RAM contents like passwords or keys). Note: on XFS or Btrfs, if `fallocate` fails with holes, use `sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress`.

---

## Real-World DevOps Use Cases

### Scenario 1: Expanding a Full AWS EC2 EBS Volume With Zero Downtime

**Situation:** A production web server on AWS EC2 hits 95% disk usage on its root volume (`/dev/nvme0n1p1`). You increase the EBS volume from 30 GB to 60 GB in the AWS Console/Terraform, but `df -h` inside Linux still shows 30 GB.

**Solution:**
1. Verify the kernel sees the enlarged underlying disk (`60G` on `nvme0n1`, `30G` on `nvme0n1p1`):
   ```bash
   lsblk
   ```
2. Extend partition `1` to fill the new disk space using `growpart` (note the space before `1`):
   - **Ubuntu/Debian:** Ensure `cloud-guest-utils` is installed.
   - **RHEL/Rocky Linux:** Ensure `cloud-utils-growpart` is installed.
   ```bash
   sudo growpart /dev/nvme0n1 1
   ```
3. Grow the file system online (without unmounting):
   - **On Ubuntu/Debian (`ext4`):**
     ```bash
     sudo resize2fs /dev/nvme0n1p1
     ```
   - **On RHEL/Rocky Linux (`xfs`):**
     ```bash
     sudo xfs_growfs /
     ```
4. Confirm with `df -hT /` that the full 60 GB is now available.

---

### Scenario 2: Attaching a Dedicated Persistent Data Volume for a Database

**Situation:** You provision a PostgreSQL server in production. Storing database files on the OS root disk risks filling the OS partition and makes snapshots/upgrades harder.

**Solution:**
1. Attach a dedicated 200 GB EBS `gp3` volume in AWS and identify it with `lsblk` (e.g., `/dev/nvme1n1`).
2. Format it directly or partition it (`mkfs.xfs /dev/nvme1n1` or `/dev/nvme1n1p1` depending on team standards—or use LVM so you can span multiple EBS volumes later).
3. Retrieve its `UUID` with `sudo blkid`.
4. Mount it at `/var/lib/postgresql` and add it to `/etc/fstab` using `UUID=...` and `defaults,nofail`.
5. Validate with `sudo findmnt --verify && sudo mount -a` before starting PostgreSQL.

---

## Troubleshooting

| Symptom / Error | Likely Cause | How to Investigate | Safe Fix |
| :--- | :--- | :--- | :--- |
| `No space left on device`, but `df -h` shows free GB | **1.** Inode exhaustion (millions of tiny files)<br>**2.** Deleted file still held open by a running process | Run `df -i` to check `IUse%`.<br>Run `sudo lsof +L1` to list deleted-but-open files. | Remove tiny temp/cache files (for inodes), or gracefully reload/restart the process holding the deleted log file (never `kill -9` a database). |
| `umount: /data: target is busy` | A shell session (`cd /data`) or service still has files open inside `/data` | Run `sudo lsof +f -- /data` or `sudo fuser -vm /data`. | `cd` out of `/data`, or cleanly stop the service using `/data`, then run `sudo umount /data`. Avoid `umount -l` in production as it hides active I/O. |
| Server boots into **Emergency Mode** after editing `/etc/fstab` | Typo in `UUID`, wrong filesystem type, or a detached volume without `nofail` | Boot into single-user/emergency shell or attach OS disk to a rescue EC2 instance. | Run `mount -o remount,rw /`, fix `/etc/fstab`, verify with `findmnt --verify`, and reboot. |
| Resized cloud disk, `lsblk` shows new size, `df -h` does not | Partition and/or file system was not expanded after resizing the block device | Compare disk size vs partition size in `lsblk`, and check `FSTYPE` with `lsblk -f`. | Run `sudo growpart <disk> <part_num>`, then `sudo resize2fs <part>` (`ext4`) or `sudo xfs_growfs <mountpoint>` (`xfs`). |

---

## Best Practices

- **Always use `UUID=` in `/etc/fstab`:** Device names like `/dev/sdb` or `/dev/nvme1n1` can change order across reboots in cloud and virtualized environments. `UUID` uniquely identifies the file system.
- **Always validate `/etc/fstab` before rebooting:** Run `sudo findmnt --verify` and `sudo mount -a`. A single syntax error can prevent a headless cloud server from booting.
- **Add `nofail` to non-critical data disks:** Using `defaults,nofail` lets the OS finish booting even if a secondary volume is temporarily detached.
- **Snapshot or back up before modifying disks:** Always take an EBS snapshot or VM snapshot before running `fdisk`, `lvreduce`, or `resize2fs`.
- **Security Hardening:**
  - Set `chmod 600` on any swap file so non-root users cannot inspect memory pages.
  - Mount untrusted or temporary directories (like `/tmp` or web upload folders) with `nodev,nosuid,noexec` where application behavior permits.
  - Enable encryption at rest (e.g., AWS EBS KMS encryption or LUKS) for volumes storing sensitive customer or compliance data.
- **Mistakes Beginners Should Avoid:**
  - Running `mkfs` on a disk that already contains data (this wipes the file system index).
  - Attempting to shrink an `xfs` file system (`xfs` only grows; shrinking requires backing up, recreating a smaller volume, and restoring).
  - Running `lvextend` without `-r` and wondering why `df -h` didn't change.

---

## Interview Preparation

### 1. What is the difference between `df` and `du`, and why can they report different numbers?
**Answer:** `df` inspects file system metadata (superblocks) to report total, used, and available space on mounted file systems. `du` traverses a directory tree and sums the sizes of visible files. They can disagree when a running process deletes a large file (like an active log file) while still holding the file descriptor open: `du` no longer sees the file, so it reports less usage, while `df` still counts those blocks as allocated until the process closes the file or restarts.

### 2. Compare `ext4` and `xfs`. When would you choose one over the other?
**Answer:** `ext4` is the default on Ubuntu/Debian and supports both growing and offline shrinking, making it flexible for general workloads. `xfs` is the default on RHEL/Rocky Linux and excels at high-throughput, parallel I/O, and large files/volumes—but it **cannot be shrunk**. Choose `xfs` for large databases or high-I/O data disks where you only expect to grow; choose `ext4` when shrink capability or broad compatibility with smaller general-purpose workloads is needed.

### 3. Why should you use `UUID` instead of `/dev/sdb1` in `/etc/fstab`?
**Answer:** Kernel device names (`/dev/sdb1`, `/dev/nvme1n1p1`) are assigned dynamically during hardware discovery and can shift if you add, remove, or reorder disks or PCIe/NVMe controllers. If `/dev/sdb1` becomes `/dev/sdc1` on reboot, `/etc/fstab` will fail to mount—or worse, mount the wrong disk. A `UUID` is stored inside the file system header itself and stays constant regardless of device order.

### 4. *(Scenario)* An application crashes with `No space left on device`, but `df -h` shows 40% free disk space. How do you troubleshoot?
**Answer:** Two main causes explain this:
1. **Inode exhaustion:** Run `df -i`. If `IUse%` is 100%, millions of tiny files (e.g., session files, mail queues, or uncleaned temp files) have consumed every file pointer. Locate the directory with many files and clean them up.
2. **Reserved root blocks (`ext4`):** By default, `ext4` reserves 5% of blocks for `root`. A non-root service hits `No space left on device` at 95% usage even though `df` shows free blocks.
*(Also check `lsof +L1` if `du` and `df` disagree, though `df -h` itself normally reflects open deleted files.)*

### 5. *(Scenario)* You expanded an AWS EBS volume from 50 GB to 100 GB, but `df -h` inside your EC2 instance still shows 50 GB. What are your exact steps?
**Answer:** Resizing the EBS block device in AWS does not automatically resize the partition or file system inside Linux:
1. Run `lsblk` to confirm the disk (`/dev/nvme0n1` or `/dev/nvme1n1`) now shows 100 GB.
2. If the volume uses a partition, extend the partition table with `sudo growpart /dev/nvme0n1 1` (or `parted`). *(Skip this step if formatted directly on the raw disk or using LVM directly on the disk.)*
3. Expand the file system online: `sudo resize2fs /dev/nvme0n1p1` for `ext4`, or `sudo xfs_growfs /mountpoint` for `xfs`.
4. Verify with `df -hT`.

---

## Quick Revision

### Key Takeaways

- Storage follows a pipeline: **Block Device → Partition / LVM → File System (`ext4`/`xfs`) → Mount Point → `/etc/fstab`**.
- `ext4` (Ubuntu/Debian default) can shrink offline and grow online; `xfs` (RHEL/Rocky default) can **only grow online** and **never shrink**.
- Always verify `/etc/fstab` changes with `sudo findmnt --verify` and `sudo mount -a` before rebooting.
- On modern AWS EC2 instances, EBS volumes appear as `/dev/nvme*` devices—always confirm device names with `lsblk`.

### Commands Cheat Sheet

| Command | Purpose | Permission | Common Example |
| :--- | :--- | :--- | :--- |
| `lsblk` | List disks, partitions, UUIDs, mounts | Normal user | `lsblk -f` |
| `fdisk` | Create/inspect MBR or GPT partitions | `sudo` / root | `sudo fdisk /dev/sdb` |
| `mkfs.ext4` / `mkfs.xfs` | Format a partition or LV | `sudo` / root | `sudo mkfs.xfs /dev/sdb1` |
| `blkid` | Print device `UUID` and filesystem type | `sudo` / root | `sudo blkid /dev/sdb1` |
| `mount` / `umount` | Attach or detach a filesystem | `sudo` / root | `sudo mount /dev/sdb1 /data` |
| `findmnt` | Verify `/etc/fstab` & view mount tree | Normal / `sudo` | `sudo findmnt --verify` |
| `df` | Show disk & inode free space | Normal user | `df -hT` / `df -i` |
| `du` | Measure directory disk usage | Normal / `sudo` | `sudo du -h --max-depth=1 /var` |
| `lvextend` | Grow an LVM volume and filesystem | `sudo` / root | `sudo lvextend -r -L +10G /dev/vg/lv` |
| `growpart` | Expand a partition to fill new disk size | `sudo` / root | `sudo growpart /dev/nvme0n1 1` |
| `resize2fs` / `xfs_growfs` | Expand `ext4` / `xfs` file system online | `sudo` / root | `sudo xfs_growfs /data` |
| `swapon` / `free` | Inspect or enable swap space | Normal / `sudo` | `swapon --show` / `free -h` |

### Remember for Real-World DevOps Work

1. **Check twice, format once:** A wrong device letter in `mkfs` or `fdisk` causes instant data loss.
2. **Watch both bytes and inodes:** Always monitor `df -h` *and* `df -i` in production alerts.
3. **Never trust `/dev/sdX` in `/etc/fstab`:** Use `UUID` + `nofail` for external volumes, and test with `mount -a` before any reboot.
