# Archive, Compression, and File Transfer
> Bundle files into single archives, compress them to save disk space and bandwidth, and transfer them securely between local machines, EC2 instances, and AWS S3.

---

## 1. Introduction
- **Archiving** combines multiple files and directories into one single file (e.g., `.tar`) without reducing size.
- **Compression** shrinks file size using mathematical algorithms (e.g., `.gz`, `.zip`) to save storage and network bandwidth.
- **Combined (`.tar.gz` / `.tgz`)** first packs files with `tar`, then compresses the bundle with `gzip` — the Linux standard for backups.
- **File Transfer** moves files securely across servers or cloud storage using SSH-based tools (`scp`, `rsync`) or cloud CLIs (`aws s3`).
- **Analogy:** Archiving is putting loose clothes into a suitcase; compression is vacuum-sealing the bag; file transfer is shipping that suitcase to another address.

---

## 2. Why Is It Needed?
- **Smaller EC2 EBS storage & S3 bills:** Compressed logs and database backups take 60%–80% less disk space.
- **Faster deployments & backups:** Sending one compressed archive over the network is much faster than transferring thousands of small files individually.
- **Preserves Linux metadata:** Tools like `tar` and `rsync` keep file permissions, ownership, and timestamps intact — critical for configs and scripts.
- **Reliable disaster recovery:** Automating `.tar.gz` backups and syncing them to S3 protects against EC2 instance failure.

---

## 3. How It Works
1. **Archive (`tar`):** Reads files, directories, and metadata (permissions, timestamps) and writes them sequentially into a single `.tar` stream.
2. **Compress (`gzip` / `zip`):** Finds repeated byte patterns and replaces them with shorter tokens to shrink the file size.
3. **Transfer (`scp` / `rsync`):** Opens an encrypted SSH tunnel (port `22`) to copy bytes; `rsync` compares timestamps/sizes (or checksums) and sends only changed blocks.
4. **Cloud Sync (`aws s3`):** Uploads archives over HTTPS directly to an S3 bucket using your EC2 IAM role credentials.

```
[App Files / Logs] ──(tar)──▶ [backup.tar] ──(gzip)──▶ [backup.tar.gz]
                                                              │
          ┌───────────────────────────────────────────────────┴──────────────────────┐
          ▼ (scp / rsync over SSH:22)                                                ▼ (aws s3 cp over HTTPS)
  [Local PC / Remote EC2]                                                    [AWS S3 Bucket]
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `tar` | Create, list, or extract `.tar` / `.tar.gz` archives | Only for root-owned paths (e.g. `/var/log`) |
| `gzip` / `gunzip` | Compress or decompress a single file (`.gz`) | Only for root-owned paths |
| `zip` / `unzip` | Create or extract `.zip` archives (Windows-friendly) | No (unless installing the package) |
| `rsync` | Fast incremental file copy/sync (local or over SSH) | Only for root-owned paths |
| `scp` | Securely copy files between local machine and EC2 over SSH | No |
| `aws s3 cp` / `sync` | Copy or sync files between EC2 and AWS S3 buckets | No |

> **OS Note (Amazon Linux 2023 vs Ubuntu):**
> - `tar`, `gzip`, and `scp` are pre-installed on both.
> - `zip`, `unzip`, and `rsync` may be missing on minimal images — install with `sudo dnf install -y zip unzip rsync` (AL2023) or `sudo apt update && sudo apt install -y zip unzip rsync` (Ubuntu).
> - `aws` CLI is pre-installed on AL2023; on Ubuntu, install via the official AWS CLI v2 bundle or snap (`sudo snap install aws-cli --classic`).

### `tar` (Tape Archive)
```bash
# Create a gzip-compressed archive (.tar.gz)
tar -czvf logs-backup.tar.gz /var/log/nginx

# List contents without extracting
tar -tvf logs-backup.tar.gz

# Extract archive into a specific directory
tar -xzvf logs-backup.tar.gz -C /tmp/restore
```
Expected output (`tar -tvf`):
```
drwxr-xr-x root/root         0 2026-01-15 10:20 var/log/nginx/
-rw-r----- root/adm       1420 2026-01-15 10:18 var/log/nginx/access.log
-rw-r----- root/adm        312 2026-01-15 10:15 var/log/nginx/error.log
```
Key flags:
- `-c`: Create a new archive
- `-x`: Extract an existing archive
- `-t`: Test / list archive contents
- `-z`: Compress/decompress with `gzip` (`.tar.gz`)
- `-v`: Verbose (show files processed)
- `-f`: Filename (must come right before the archive name)
- `-C`: Change target directory before extracting

### `gzip` and `zip`
```bash
# Compress a single file (replaces app.log with app.log.gz)
gzip app.log

# Keep original file while compressing
gzip -k app.log

# Decompress a .gz file
gunzip app.log.gz

# Create and extract a .zip archive (cross-platform with Windows)
zip -r project-backup.zip ./app-config
unzip project-backup.zip -d ./restored-config
```
Expected output (`zip -r`):
```
  adding: app-config/ (stored 0%)
  adding: app-config/nginx.conf (deflated 54%)
  adding: app-config/env.example (deflated 32%)
```

### `scp` and `rsync`
```bash
# Copy a local file to EC2 (run from Windows PowerShell)
scp -i "your-key.pem" .\app.zip ec2-user@<EC2-PUBLIC-IP>:/home/ec2-user/

# Download a backup from EC2 to Windows (run from Windows PowerShell)
scp -i "your-key.pem" ec2-user@<EC2-PUBLIC-IP>:/home/ec2-user/logs-backup.tar.gz .\

# Sync directory locally or to another EC2 (incremental + compressed)
rsync -avz --progress ./app-config/ /tmp/backup-config/

# Sync over SSH using a specific key
rsync -avz -e "ssh -i /path/to/key.pem" ./deploy/ ec2-user@<TARGET-IP>:/var/www/app/
```
Expected output (`rsync -avz`):
```
sending incremental file list
./
nginx.conf
env.example

sent 1,024 bytes  received 57 bytes  2,162.00 bytes/sec
total size is 2,340  speedup is 2.16
```
Key `rsync` flags:
- `-a`: Archive mode (recursive + preserves permissions, symlinks, timestamps)
- `-v`: Verbose output
- `-z`: Compress data during transfer
- `--delete`: Remove files in destination that no longer exist in source *(use carefully!)*
- **Trailing slash rule:** `src/` copies the **contents** of `src`; `src` (no slash) copies the **folder itself** into destination.

### `aws s3`
```bash
# Upload an archive to S3
aws s3 cp logs-backup.tar.gz s3://my-devops-backups/ec2/

# Sync a folder to S3 (uploads only new/modified files)
aws s3 sync /tmp/backups/ s3://my-devops-backups/ec2/backups/
```
Expected output (`aws s3 cp`):
```
upload: ./logs-backup.tar.gz to s3://my-devops-backups/ec2/logs-backup.tar.gz
```

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Install Utilities & Create Sample Files
1. Install `zip`, `unzip`, and `rsync`, then create a test directory with sample files:
```bash
# Amazon Linux 2023:
sudo dnf install -y zip unzip rsync
# Ubuntu:
# sudo apt update && sudo apt install -y zip unzip rsync

mkdir -p ~/devops-lab/logs ~/devops-lab/restore
echo "INFO Server started on port 80" > ~/devops-lab/logs/app.log
echo "server { listen 80; }" > ~/devops-lab/nginx.conf
```
**Teaches:** Preparing consistent archiving and sync tools across AL2023 and Ubuntu.

### Exercise 2: Create, Verify, and Extract a `.tar.gz` Backup
1. Bundle and compress `~/devops-lab` (excluding `restore`), verify it, and extract it:
```bash
cd ~
tar -czvf lab-backup.tar.gz --exclude="devops-lab/restore" devops-lab/
ls -lh lab-backup.tar.gz
tar -tvf lab-backup.tar.gz
tar -xzvf lab-backup.tar.gz -C ~/devops-lab/restore
```
Expected output (`tar -tvf` & `ls -lh`):
```
-rw-r--r--. 1 ec2-user ec2-user 310 Jan 15 10:30 lab-backup.tar.gz
drwxr-xr-x ec2-user/ec2-user 0 2026-01-15 10:29 devops-lab/
-rw-r--r-- ec2-user/ec2-user 26 2026-01-15 10:29 devops-lab/nginx.conf
drwxr-xr-x ec2-user/ec2-user 0 2026-01-15 10:29 devops-lab/logs/
-rw-r--r-- ec2-user/ec2-user 30 2026-01-15 10:29 devops-lab/logs/app.log
```
**Teaches:** How to exclude directories during backup and safely extract into a separate folder without overwriting live files.

### Exercise 3: Download the Backup to Windows Using `scp`
1. Open a **new Windows PowerShell** window (keep your SSH session open) and download the archive:
```powershell
# Run from Windows PowerShell (replace username and IP)
scp -i "your-key.pem" ec2-user@<EC2-PUBLIC-IP>:/home/ec2-user/lab-backup.tar.gz .\
dir lab-backup.tar.gz
```
Expected output:
```
lab-backup.tar.gz                             100%  310     6.2KB/s   00:00
```
**Teaches:** Securely pulling EC2 backups or logs directly to your local workstation over SSH.

### Exercise 4: Incremental Backup with `rsync`
1. Back on your EC2 SSH session, run `rsync` once, add a new file, and run `rsync` again:
```bash
rsync -avz ~/devops-lab/logs/ ~/devops-lab/logs-mirror/
echo "WARN High memory usage" >> ~/devops-lab/logs/app.log
rsync -avz ~/devops-lab/logs/ ~/devops-lab/logs-mirror/
```
Expected output (second run transfers only the updated file):
```
sending incremental file list
app.log

sent 145 bytes  received 41 bytes  372.00 bytes/sec
total size is 54  speedup is 0.29
```
**Teaches:** Why `rsync` is preferred over `cp` or `scp` for repeated backups — it skips unchanged files.

### Exercise 5: Upload Backup to S3 & Clean Up
> ⚠️ **Prerequisite:** Attach an **IAM Role** (e.g., `AmazonS3FullAccess` or scoped bucket policy) to your EC2 instance. Never hardcode AWS access keys on EC2.

1. Create a uniquely named bucket, upload the backup, verify it, and clean up:
```bash
# Replace <unique-suffix> with your initials + date
aws s3 mb s3://ec2-archive-lab-<unique-suffix>
aws s3 cp ~/lab-backup.tar.gz s3://ec2-archive-lab-<unique-suffix>/backups/
aws s3 ls s3://ec2-archive-lab-<unique-suffix>/backups/
```
Expected output:
```
make_bucket: ec2-archive-lab-<unique-suffix>
upload: ./lab-backup.tar.gz to s3://ec2-archive-lab-<unique-suffix>/backups/lab-backup.tar.gz
2026-01-15 10:35:12        310 lab-backup.tar.gz
```
2. **Cleanup (avoid S3 storage charges):**
```bash
# Warning: --force permanently deletes the bucket and all objects inside it
aws s3 rb s3://ec2-archive-lab-<unique-suffix> --force
rm -rf ~/devops-lab ~/lab-backup.tar.gz
```

---

## 6. Real-World DevOps Usage
- **Nginx & System Log Archiving:** Cron jobs and `logrotate` compress daily Nginx/application logs into `.gz` files and ship them to S3 for compliance and debugging.
- **CI/CD Artifact Packaging (Jenkins / GitHub Actions):** Build pipelines package compiled code into `.tar.gz` or `.zip` artifacts and push them to S3 or deploy servers via `scp`/`rsync`.
- **Zero-Downtime Static Deployments (Ansible / Rsync):** Deployment scripts use `rsync -avz --delete` over SSH to push only changed frontend assets to Nginx web roots.
- **Docker & Database Snapshots:** Engineers export Docker images (`docker save | gzip > image.tar.gz`) or database dumps (`pg_dump | gzip > db.sql.gz`) before transferring them to S3.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `tar: Removing leading '/' from member names` | You archived an absolute path (e.g. `/var/log`) | Normal safety behavior (`tar` strips `/` so extraction won't overwrite root paths); use `-C` when extracting |
| `gzip: stdin: not in gzip format` | Running `tar -xzvf` on a `.zip`, plain `.tar`, or corrupted file | Check actual file type with `file filename` and use `unzip` or `tar -xvf` accordingly |
| `zip: command not found` / `rsync: command not found` | Package not pre-installed on minimal EC2 AMI | Install via `sudo dnf install -y zip rsync` (AL2023) or `sudo apt install -y zip rsync` (Ubuntu) |
| `Permission denied (publickey)` on `scp` / `rsync` | Wrong `.pem` key, wrong EC2 user (`ec2-user` vs `ubuntu`), or bad key permissions | Verify username/key path; on Linux/macOS run `chmod 400 your-key.pem` |
| `rsync` created an extra subfolder inside destination | Forgot trailing slash `/` on source path | Add trailing slash: `rsync -avz src/ dest/` instead of `src dest/` |
| `An error occurred (AccessDenied) when calling PutObject` | EC2 has no IAM Role or lacks S3 write permissions | Attach an IAM Instance Profile with `s3:PutObject` / `s3:ListBucket` permissions |

---

## 8. Interview Questions

**Beginner:**
1. Q: What is the difference between `tar` and `gzip`?
   A: `tar` bundles multiple files and directories into one archive without compressing them; `gzip` compresses a single file to reduce size. Using `tar -czf` combines both.

2. Q: How do you extract a `.tar.gz` file to a different directory without changing your current working directory?
   A: Use the `-C` flag: `tar -xzvf archive.tar.gz -C /target/path`.

3. Q: When should you choose `zip` over `tar.gz`?
   A: Use `zip` when sharing archives with Windows users or tools (like AWS Lambda deployments) that expect `.zip`; use `tar.gz` on Linux when preserving exact Unix permissions and symlinks matters.

**Intermediate:**
4. Q: You need to deploy a 500 MB build folder to an EC2 web server every hour, and only 5 MB changes per build. Would you use `scp` or `rsync`, and why?
   A: `rsync -avz`, because `scp` re-copies all 500 MB every time, whereas `rsync` transfers only the changed 5 MB delta while compressing data in transit.

5. Q: What happens if you run `rsync -avz --delete /tmp/empty/ /var/www/html/` by mistake, and how do you prevent such accidents?
   A: `--delete` wipes all files in `/var/www/html/` that are not in `/tmp/empty/`. Always test destructive `rsync` commands first with `--dry-run` (`-n`).

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| `tar` | Packs/unpacks multiple files; preserves Linux permissions |
| `gzip` | Compresses single files (`.gz`); pairs with `tar` as `.tar.gz` |
| `zip` / `unzip` | Cross-platform archive + compression format |
| `scp` | One-off secure file copy over SSH (`port 22`) |
| `rsync` | Fast incremental sync; trailing `/` on source copies contents only |
| `aws s3 cp` / `sync` | Transfers EC2 backups to S3 over HTTPS using IAM Roles |

**Must-remember commands:**
```bash
tar -czvf backup.tar.gz /path/to/dir   # Create compressed archive
tar -xzvf backup.tar.gz -C /restore    # Extract archive to target directory
tar -tvf backup.tar.gz                 # Inspect archive without extracting
rsync -avz --dry-run src/ dest/        # Preview incremental sync safely
scp -i "key.pem" file ec2-user@IP:/tmp # Copy local file to EC2 over SSH
aws s3 cp backup.tar.gz s3://bucket/   # Upload backup to AWS S3
```

---
*Topic 19 of 20 | Linux Fundamentals for DevOps*
