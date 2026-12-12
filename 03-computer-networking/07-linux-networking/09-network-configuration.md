# Linux Network Configuration (Netplan)

### 1. What is it?
**Netplan** is Ubuntu's default network configuration utility that uses simple **YAML** (human-readable key-value configuration files) stored in `/etc/netplan/` to describe how network interfaces should behave. Instead of managing networks directly, Netplan translates these YAML files into instructions for a **renderer** (the underlying background service that actually configures the network), such as **systemd-networkd** on servers or **NetworkManager** on desktops.

---

### 2. Why is it needed?
* **Replaces fragmented legacy configs:** Older Linux systems relied on `/etc/network/interfaces` or manual `ip` commands, which were error-prone and disappeared after a reboot unless scripted properly.
* **Single declarative source of truth:** You describe the *desired state* (IP address, gateway, DNS servers, VLANs) in one YAML file rather than writing step-by-step shell commands.
* **Safe remote changes:** Applying bad network settings over SSH can lock you out of an EC2 instance or server permanently; Netplan includes a built-in rollback timer (`netplan try`).
* **Cloud-ready automation:** Cloud providers like AWS EC2 use `cloud-init` to automatically generate `/etc/netplan/50-cloud-init.yaml` on boot for dynamic DHCP or multi-NIC setups.

---

### 3. How does it work?
1. **Configuration files are read:** Netplan scans `/etc/netplan/*.yaml` in alphabetical order (later files override earlier ones for matching settings).
2. **Validation and generation (`netplan generate`):** Netplan checks YAML syntax and converts your settings into backend files inside `/run/systemd/network/` (for `systemd-networkd`) or `/run/NetworkManager/` (for `NetworkManager`).
3. **Renderer applies the network:** On Ubuntu Server and AWS EC2, `systemd-networkd` reads those generated files and configures the Linux kernel's network interfaces, IP addresses, and routes.
4. **DNS is wired via `systemd-resolved`:** Netplan passes `nameservers` to `systemd-resolved` (Ubuntu's local DNS resolver service), which updates `/run/systemd/resolve/stub-resolv.conf`—the target that `/etc/resolv.conf` points to via a symbolic link.
5. **Safe testing (`netplan try`):** Before committing changes permanently, Netplan applies the config temporarily and starts a 120-second countdown; if you don't confirm, it automatically reverts to the previous working config.

---

### 4. Real-world example
Think of Netplan like **an architect's blueprint**, while `systemd-networkd` is the **construction crew**. You don't personally lay bricks or wire electricity (running low-level `ip addr` and `ip route` commands). Instead, you hand the blueprint (`/etc/netplan/01-netcfg.yaml`) to the foreman (`netplan`), who translates it into exact work orders for the crew (`systemd-networkd`). And `netplan try` is like a **dead-man's switch**: if the crew accidentally cuts power to your remote control room, they automatically undo the last change after 2 minutes so you aren't locked out.

---

### 5. Technical example

Suppose you are connected from your **Windows laptop via SSH** to an **Ubuntu 24.04 EC2 instance** in an AWS VPC. You want to inspect the Netplan config, add a secondary private IP and custom DNS servers, test it safely without losing SSH access, and verify `/etc/resolv.conf`.

```
+-------------------+        SSH (Port 22)        +------------------------------------------+
|  Windows Laptop   | --------------------------> |         Ubuntu Server (AWS EC2)          |
+-------------------+                             |                                          |
                                                  |  /etc/netplan/50-cloud-init.yaml         |
                                                  |        |  (sudo netplan try / apply)     |
                                                  |        v                                 |
                                                  |  systemd-networkd  ---> eth0 / ens5 IPs  |
                                                  |  systemd-resolved  ---> /etc/resolv.conf |
                                                  +------------------------------------------+
```

#### Step 1: Check existing Netplan configuration
Read the active YAML file (`sudo` is recommended because Netplan files should have `600` permissions readable only by root).

```bash
ls -l /etc/netplan/
sudo cat /etc/netplan/50-cloud-init.yaml
```

**Sample Output:**
```text
total 4
-rw------- 1 root root 512 Dec 12 10:15 50-cloud-init.yaml

network:
  version: 2
  renderer: networkd
  ethernets:
    ens5:
      dhcp4: true
      nameservers:
        addresses: [10.0.0.2, 1.1.1.1]
```

**Output explanation:**
* `-rw-------` (`chmod 600`): Only `root` can read/write this file. Loose permissions (like `644`) trigger warnings or security issues if Wi-Fi/tunnel credentials exist.
* `renderer: networkd`: Tells Netplan to use `systemd-networkd`.
* `ens5`: The primary network interface name on Nitro-based AWS EC2 instances (equivalent to `eth0` on older VMs).
* `dhcp4: true`: Gets its primary IPv4 address and default route automatically from the AWS VPC DHCP server.

#### Step 2: Add a static secondary IP or custom config safely
Create an override file `/etc/netplan/99-custom.yaml` (using `sudo`), keeping `50-cloud-init.yaml` untouched:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens5:
      addresses:
        - 10.0.1.50/24
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

Lock permissions and test safely with `netplan try` (`sudo` required):

```bash
sudo chmod 600 /etc/netplan/99-custom.yaml
sudo netplan try
```

**Sample Output:**
```text
Do you want to keep these settings?

Press ENTER before the timeout to accept the new configuration

Changes will revert in 118 seconds
Configuration accepted.
```

**Output explanation:**
* Netplan validates the YAML, applies it, and waits 120 seconds.
* If your SSH session freezes because of a bad IP or gateway, do nothing—after 120 seconds, Netplan rolls back and restores your SSH connection.
* If SSH still works, press `ENTER` to commit (`Configuration accepted.`).
* *(Note: `sudo netplan apply` applies immediately without a safety rollback—only use it in automated scripts or console access.)*

#### Step 3: Verify `systemd-networkd` and DNS in `/etc/resolv.conf`
No `sudo` is needed for read-only verification commands:

```bash
networkctl status ens5
ls -l /etc/resolv.conf
cat /etc/resolv.conf
resolvectl status ens5
```

**Sample Output:**
```text
● 2: ens5
                     Link File: /usr/lib/systemd/network/99-default.link
                  Network File: /run/systemd/network/10-netplan-ens5.network
                         State: routable (configured)
                  Online state: online
                       Address: 10.0.1.15
                                10.0.1.50
                       Gateway: 10.0.1.1
                           DNS: 1.1.1.1
                                8.8.8.8

lrwxrwxrwx 1 root root 39 Oct 10 08:00 /etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf

nameserver 127.0.0.53
options edns0 trust-ad
search ec2.internal
```

**Output explanation:**
* `Network File: /run/systemd/network/10-netplan-ens5.network`: Confirms Netplan generated the config and `systemd-networkd` applied it (`routable (configured)`).
* `/etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf`: `/etc/resolv.conf` is a symlink managed by `systemd-resolved`, not a static file.
* `nameserver 127.0.0.53`: Applications send DNS queries to this local stub IP; `systemd-resolved` forwards them to `1.1.1.1` / `8.8.8.8` (which `resolvectl status` displays).

---

### 6. Important points
* **YAML indentation is strict:** Use spaces only (never tabs). A 2-space misalignment will fail `netplan try` or `netplan generate`.
* **Never hand-edit `/etc/resolv.conf`:** Because it is a symlink to `/run/systemd/resolve/stub-resolv.conf`, manual edits are overwritten on reboot or `netplan apply`. Always set DNS under `nameservers:` in Netplan YAML.
* **Preserve `50-cloud-init.yaml` on cloud VMs:** On AWS EC2, `cloud-init` regenerates `50-cloud-init.yaml` on boot unless disabled. Put custom overrides in a higher-numbered file like `/etc/netplan/99-custom.yaml` (or disable cloud-init networking if managing everything manually).
* **Always restrict permissions:** Keep Netplan YAML files at `chmod 600` (`sudo chmod 600 /etc/netplan/*.yaml`) so non-root users cannot inspect network secrets.
* **Know your renderer:**

| Feature / Renderer | `systemd-networkd` (`networkd`) | `NetworkManager` |
| :--- | :--- | :--- |
| **Default environment** | Ubuntu Server, AWS EC2, containers/VMs | Ubuntu Desktop, laptops |
| **Best for** | Static servers, cloud instances, headless Linux | Dynamic Wi-Fi, VPN GUI switching |
| **Inspection CLI** | `networkctl status`, `networkctl list` | `nmcli device status` |

---

### 7. DevOps relevance
* **Linux Administration:** Standard way to configure static IPs, secondary NICs, VLANs, bonding, and bridges across Ubuntu LTS servers (`20.04`, `22.04`, `24.04`).
* **AWS & Cloud Infrastructure:** EC2 instances attach Elastic Network Interfaces (ENIs) via `cloud-init` + Netplan; when attaching a second ENI to an Ubuntu EC2 instance for multi-subnet routing or Nginx binding, you configure policy routing and secondary IPs in `/etc/netplan/`.
* **Docker & Kubernetes:** Container runtimes and CNI plugins (like Calico or Flannel) rely on host DNS (`/etc/resolv.conf`). Knowing that `127.0.0.53` is a loopback stub explains why Kubernetes/Docker sometimes need `/run/systemd/resolve/resolv.conf` (upstream DNS list) instead of the `127.0.0.53` stub inside containers to prevent DNS loops.
* **CI/CD & Infrastructure as Code (Ansible/Terraform):** Configuration management tools template `/etc/netplan/*.yaml` files and validate them with `netplan generate` before applying, ensuring zero-downtime, reproducible server provisioning.

---

### 8. Quick revision
* **Netplan** reads YAML files from `/etc/netplan/` and translates them for a backend renderer—usually `systemd-networkd` on Ubuntu servers.
* **Always test remote changes with `sudo netplan try`** (120-second auto-rollback) before committing with `ENTER`; avoid running `netplan apply` blindly over SSH.
* **Configure DNS inside Netplan YAML (`nameservers:`)**, not by editing `/etc/resolv.conf`, which is a symlink managed by `systemd-resolved` pointing to `127.0.0.53`.
* **Verify live state** using `networkctl status` (interfaces/routes) and `resolvectl status` (actual upstream DNS servers).
* **Keep YAML files secure (`chmod 600`) and space-indented**, using higher-numbered files like `99-custom.yaml` to avoid conflicts with `50-cloud-init.yaml`.
