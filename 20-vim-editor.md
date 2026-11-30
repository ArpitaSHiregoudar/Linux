# Vim Editor Essentials
> Terminal-based text editor for creating, navigating, and modifying configuration files directly on remote Linux servers.

---

## 1. Introduction
- **Vim** (Vi IMproved) is a lightweight, keyboard-driven text editor built for terminal sessions over SSH.
- Unlike Notepad or VS Code, Vim uses **modes** so the same keys can navigate text, run commands, or type characters.
- Works over low-bandwidth SSH connections with no GUI or mouse required.
- Installed by default (as `vi` or `vim`) on almost every Linux distribution and container image.
- **Analogy:** Think of Vim like a car gearshift — **Normal mode** is Drive (moving around), **Insert mode** is typing cargo in, and **Command-line mode** is the dashboard controls (save, quit, search/replace).

---

## 2. Why Is It Needed?
- **No GUI on cloud servers:** EC2 instances only give you an SSH terminal; graphical editors are unavailable.
- **Always present in emergencies:** Even minimal AMIs and rescue environments include `vi`/`vim` when other editors like `nano` are missing.
- **Fast config editing:** Jump to exact line numbers, delete blocks, and run global search-and-replace in a few keystrokes.
- **Default for DevOps tools:** `visudo`, `crontab -e`, `git commit`, and `kubectl edit` open `vi`/`vim` automatically.

---

## 3. How It Works
1. Launching `vim filename` opens the file in **Normal mode** (navigation and editing commands, not typing).
2. Pressing `i`, `a`, or `o` switches to **Insert mode**, where keystrokes type text into a temporary buffer in memory.
3. Pressing `Esc` returns to **Normal mode** from any other mode.
4. Pressing `:` in Normal mode opens **Command-line mode** at the bottom bar to save (`:w`), quit (`:q`), or search/replace (`:%s`).
5. Pressing `v` in Normal mode enters **Visual mode** to highlight lines or blocks for copying (`y`) or deleting (`d`).

```
                  +--- i / a / o ---> [ INSERT MODE ]
                  |    (type text)          |
                  |                        Esc
                  |                         v
[ COMMAND-LINE ] <--- : --- [ NORMAL MODE ] --- v ---> [ VISUAL MODE ]
  (:w, :q, :%s)   --- Enter/Esc ---> (navigate) <--- Esc --- (select)
```

---

## 4. Important Commands

| Command | What it does | Needs sudo? |
|---------|-------------|-------------|
| `vim file.txt` | Opens or creates `file.txt` in Vim | No |
| `sudo vim /etc/nginx/nginx.conf` | Opens a system config file with root write permission | Yes |
| `vim +25 file.txt` | Opens `file.txt` and jumps directly to line 25 | No |
| `vim -R /etc/hosts` | Opens file in Read-Only mode to prevent accidental edits | No |
| `which vim` | Checks whether full `vim` is installed and shows its path | No |

### Opening & Checking Vim Version
```bash
# Check if vim is installed (note AL2023 vs Ubuntu differences)
which vim vi
```
Expected output on Ubuntu (or AL2023 after installing `vim`):
```
/usr/bin/vim
/usr/bin/vi
```
> **AL2023 vs Ubuntu:** Ubuntu Server pre-installs `vim`. Amazon Linux 2023 minimal AMIs ship `vi` (`vim-minimal`) by default; install full `vim` with `sudo dnf install -y vim` (Ubuntu: `sudo apt update && sudo apt install -y vim`).

### Essential In-Editor Keystrokes (Normal & Command-Line Modes)

| Keys / Command | Mode | Action |
|---------------|------|--------|
| `i` / `a` / `o` | Normal -> Insert | Insert before cursor / append after cursor / open new line below |
| `Esc` | Any -> Normal | Return to Normal mode |
| `h` `j` `k` `l` | Normal | Move left, down, up, right (arrow keys also work) |
| `gg` / `G` / `:15` | Normal | Jump to top / bottom / line 15 |
| `dd` / `yy` / `p` | Normal | Delete (cut) line / yank (copy) line / paste below |
| `u` / `Ctrl+r` | Normal | Undo last change / redo |
| `/pattern` (`n` / `N`) | Normal | Search forward for `pattern` (`n` next, `N` previous) |
| `:%s/old/new/g` | Command-line | Replace all `old` with `new` across the entire file |
| `:set nu` | Command-line | Show line numbers (`:set nonu` to hide) |
| `:w` / `:q` / `:wq` / `:q!` | Command-line | Save / quit / save & quit / force quit without saving |

### Search, Replace & Syntax Check Workflow
```bash
# Inside Vim (Command-line mode), replace port 80 with 8080 with confirmation
:%s/80/8080/gc

# Verify changes from the shell after saving with :wq
grep -n "8080" app.conf
```
Expected output:
```
3:listen 8080;
```

---

## 5. AWS EC2 Practical

> 🖥️ **Connect to your EC2 first:**
> ```powershell
> # From Windows PowerShell
> ssh -i "your-key.pem" ec2-user@your-ec2-public-ip
> # Ubuntu: replace ec2-user with ubuntu
> ```

### Exercise 1: Verify or Install Vim & Create a Practice File
1. Check if `vim` is installed and create a working directory:
```bash
mkdir -p ~/vim-lab && cd ~/vim-lab
which vim || echo "vim not found, use vi or install vim"
```
Expected output (Amazon Linux 2023 without full `vim`, or Ubuntu with `vim`):
```
/usr/bin/vim
```
*(On Amazon Linux 2023, if `vim` is missing, run `sudo dnf install -y vim`.)*
2. **What this teaches:** Verifying editor availability on a fresh EC2 instance before editing configs.

### Exercise 2: Create a Config File Using Modes (`i`, `Esc`, `:wq`)
1. Open a new file in Vim:
```bash
vim app.env
```
2. Press `i` (you will see `-- INSERT --` at the bottom), then type:
```ini
APP_ENV=staging
APP_PORT=3000
LOG_LEVEL=debug
DB_HOST=localhost
```
3. Press `Esc`, then type `:wq` and press `Enter` to save and exit.
4. Confirm the file contents from the shell:
```bash
cat ~/vim-lab/app.env
```
Expected output:
```
APP_ENV=staging
APP_PORT=3000
LOG_LEVEL=debug
DB_HOST=localhost
```
5. **What this teaches:** The core Vim loop — open, switch to Insert mode, return to Normal mode (`Esc`), save and quit (`:wq`).

### Exercise 3: Navigate, Edit, Undo, and Search/Replace
1. Reopen the file with line numbers enabled:
```bash
vim -c "set nu" ~/vim-lab/app.env
```
2. Practice these Normal-mode commands in order:
   - Press `G` to jump to the last line, then `gg` to jump back to line 1.
   - Type `/LOG_LEVEL` and press `Enter` to jump to the matching line.
   - Press `dd` to delete that line, then press `u` to undo and bring it back.
   - Type `:%s/staging/production/g` and press `Enter` to replace `staging` with `production`.
   - Type `:wq` and press `Enter`.
3. Verify the change:
```bash
cat ~/vim-lab/app.env
```
Expected output:
```
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=debug
DB_HOST=localhost
```
4. **What this teaches:** Fast cursor navigation, safe deletion/undo, and bulk search-and-replace without manual retyping.

### Exercise 4: Safely Edit a System Config File with `sudo`
1. Back up `/etc/hosts` before editing (best practice on production EC2):
```bash
sudo cp /etc/hosts /etc/hosts.bak
```
2. Open `/etc/hosts` with `sudo` and jump to the end:
```bash
sudo vim + /etc/hosts
```
3. Press `o` to open a new line below, type `127.0.0.1   local-app.internal`, press `Esc`, then type `:wq` and press `Enter`.
4. Verify the entry:
```bash
tail -n 2 /etc/hosts
```
Expected output:
```
127.0.0.1   local-app.internal
```
5. **What this teaches:** Always taking a backup before modifying `/etc/` files and using `sudo vim` for root-owned configs.

### Exercise 5: Cleanup
1. Restore `/etc/hosts` and remove the lab folder (no AWS resources were created, so no extra charges apply):
```bash
sudo mv /etc/hosts.bak /etc/hosts
rm -rf ~/vim-lab
```
Expected output: *(No output on success; exit code 0.)*

---

## 6. Real-World DevOps Usage
- **Nginx & Apache tuning:** Quickly editing `/etc/nginx/nginx.conf` or virtual host files on EC2 and validating with `sudo nginx -t`.
- **Docker & Compose hotfixes:** Inspecting and updating `Dockerfile` or `compose.yaml` directly on build/staging servers.
- **Git & Kubernetes workflows:** Writing merge/rebase messages in `git` and editing live manifests via `kubectl edit deployment <name>` (which uses Vim by default).
- **Ansible & Jenkins servers:** Modifying `inventory` hosts, `ansible.cfg`, or `/etc/ssh/sshd_config` over SSH without downloading files locally.

---

## 7. Troubleshooting

| Error / Problem | Cause | Fix |
|----------------|-------|-----|
| `E37: No write since last change` | Tried `:q` after modifying the file without saving | Run `:wq` to save and exit, or `:q!` to discard changes and exit |
| `E212: Can't open file for writing` / `readonly option is set` | Opened a root-owned file (e.g., `/etc/...`) without `sudo` | Quit with `:q!` and reopen with `sudo vim <file>`, or save inside Vim via `:w !sudo tee %` |
| `E325: ATTENTION Found a swap file ".file.swp"` | Previous SSH session dropped or another Vim session has the file open | Check `ps aux \| grep vim`; if no session is active, press `R` (recover) or `D` (delete swap file) |
| `-bash: vim: command not found` | Minimal AMI (like AL2023) only ships `vi` | Use `vi <file>` immediately, or install Vim: `sudo dnf install -y vim` (AL2023) / `sudo apt install -y vim` (Ubuntu) |
| Pressing `Esc` doesn't exit or terminal freezes (`Ctrl+s`) | Accidentally pressed `Ctrl+s` (XOFF terminal flow control) instead of `:w` | Press `Ctrl+q` to unfreeze the terminal, then press `Esc` and `:w` |

---

## 8. Interview Questions

**Beginner:**
1. Q: What are the three main modes in Vim?
   A: **Normal mode** (navigation and commands, default on open), **Insert mode** (typing text via `i`/`a`/`o`), and **Command-line mode** (saving, quitting, and search/replace via `:`).

2. Q: How do you exit Vim without saving your changes?
   A: Press `Esc` to enter Normal mode, type `:q!`, and press `Enter`.

3. Q: What is the difference between `dd`, `yy`, and `p` in Normal mode?
   A: `dd` cuts (deletes) the current line, `yy` copies (yanks) the current line, and `p` pastes the copied/cut text below the cursor.

**Intermediate:**
4. Q: You edited `/etc/nginx/nginx.conf` for 10 minutes in Vim, ran `:wq`, and got `E212: Can't open file for writing` because you forgot `sudo`. How do you save your work without losing your edits?
   A: Run `:w !sudo tee % >/dev/null` inside Vim (entering your password if prompted), then reload/quit with `:q!`.

5. Q: How do you replace every occurrence of `http://` with `https://` in a config file inside Vim?
   A: In Normal mode, run `:%s/http:\/\//https:\/\//g` (or use `#` as a delimiter to avoid escaping slashes: `:%s#http://#https://#g`).

---

## 9. Quick Revision

| Concept | Key Point |
|---------|-----------|
| Default mode | Vim always opens in **Normal mode** (`Esc` brings you back from anywhere) |
| Insert text | `i` (before cursor), `a` (after cursor), `o` (new line below) |
| Save / Quit | `:w` (save), `:q` (quit), `:wq` (save & quit), `:q!` (force quit) |
| Navigation | `gg` (top), `G` (bottom), `:<num>` (go to line), `/word` (search) |
| Edit lines | `dd` (delete), `yy` (copy), `p` (paste), `u` (undo), `Ctrl+r` (redo) |
| Search & Replace | `:%s/old/new/g` (add `c` at the end to confirm each match) |

**Must-remember commands:**
```bash
sudo vim /etc/nginx/nginx.conf   # Edit a protected system config file
:wq                              # Save changes and exit Vim
:q!                              # Exit Vim and discard all unsaved changes
:%s/old/new/g                    # Replace all occurrences of 'old' with 'new'
```

---
*Topic 20 of 20 | Linux Fundamentals for DevOps*
