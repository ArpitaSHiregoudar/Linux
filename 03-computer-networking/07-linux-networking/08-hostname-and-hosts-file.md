# Hostname and /etc/hosts

### 1. What is it?
A **hostname** is the human-readable name assigned to a computer or server (for example, `web-prod-01`) so administrators and applications can identify it easily instead of using IP addresses. **`/etc/hosts`** is a plain-text configuration file on Linux that maps hostnames directly to IP addresses locally on that machine. Together with **`/etc/nsswitch.conf`** (the Name Service Switch configuration file that defines the lookup order for system databases), they control how Linux identifies itself and resolves names to IP addresses before querying external **DNS** (Domain Name System) servers.

---

### 2. Why is it needed?
- **Easy server identification:** Recognizing `app-server-01` in a terminal prompt, log file, or monitoring dashboard is far less error-prone than memorizing `10.0.2.47`.
- **Fast local name resolution:** Looking up an entry in `/etc/hosts` happens locally in memory/disk without waiting for a network round-trip to a DNS server.
- **Works without DNS or internet:** During early boot, isolated lab setups, or DNS outages, critical services can still locate `localhost` (`127.0.0.1`) and internal hosts.
- **Safe local overrides for testing:** Developers and DevOps engineers can temporarily point a production domain (like `api.example.com`) to a staging server or local container IP without changing public DNS records.
- **Predictable lookup order:** `/etc/nsswitch.conf` lets administrators control whether local files (`/etc/hosts`) or DNS servers are checked first.

---

### 3. How does it work?
1. **Setting/Reading the machine's identity (`hostnamectl`):**
   - Linux stores its permanent (**static**) hostname in `/etc/hostname` and keeps the active name in the kernel.
   - Running `hostnamectl` reads or updates the hostname cleanly via `systemd` without requiring a reboot.
2. **Application requests a name lookup:**
   - When you run `ssh web-db`, `curl http://api.internal`, or `ping localhost`, the program calls the C library resolver (such as `getaddrinfo()`).
3. **Checking `/etc/nsswitch.conf` for lookup order:**
   - The resolver reads the `hosts:` line in `/etc/nsswitch.conf` from left to right.
   - Typically, `files` appears before `dns` (for example: `hosts: files dns`).
4. **Checking `/etc/hosts` first (`files`):**
   - Because `files` is first, Linux scans `/etc/hosts` line by line for a matching hostname.
   - If a match is found, Linux immediately returns that IP address and **never contacts DNS**.
5. **Falling back to DNS (`dns`):**
   - If no match exists in `/etc/hosts`, the resolver moves to the next source (`dns`) and queries the DNS servers configured on the system (such as `/etc/resolv.conf` or `systemd-resolved`).

---

### 4. Real-world example
Think of `/etc/hosts` like the **personal contacts list saved on your phone**, while **DNS** is like calling **directory assistance (or searching online)**:
- When you want to call "Mom," your phone checks your local **Contacts** first (`files` in `/etc/nsswitch.conf`).
- If "Mom" is saved there (`/etc/hosts`), it dials her number immediately without asking anyone else.
- If the name is not in your contacts, your phone searches an online directory (**DNS**) to find the number.
- Meanwhile, the **hostname** is simply your own phone's device name (like `Arpit-Phone`) that shows up when you connect to Wi-Fi or Bluetooth.

---

### 5. Technical example

Consider an **Ubuntu Linux EC2 instance** inside an **AWS VPC** where you want to rename the server cleanly and point `db.internal` to a private database EC2 instance (`10.0.1.25`) before any DNS lookup happens.

#### Name Resolution Flow (ASCII Diagram)

```text
  Command: curl http://db.internal
                 │
                 ▼
      ┌──────────────────────┐
      │  /etc/nsswitch.conf  │  hosts: files dns
      └──────────┬───────────┘
                 │
        Step 1: "files"
                 ▼
      ┌──────────────────────┐     Match found!
      │     /etc/hosts       │ ──────────────────► Return 10.0.1.25
      │ 10.0.1.25 db.internal│                     (DNS skipped)
      └──────────┬───────────┘
                 │
         No match found
                 ▼
        Step 2: "dns"
      ┌──────────────────────┐
      │   AWS VPC DNS /      │ ──────────────────► Query external DNS
      │   /etc/resolv.conf   │
      └──────────────────────┘
```

#### Step 1: Check and change the server hostname with `hostnamectl`

Viewing the hostname does **not** require `sudo`:

```bash
hostnamectl
```

**Sample Output** (illustrative):
```text
 Static hostname: ip-10-0-1-12
       Icon name: computer-vm
         Chassis: vm
Operating System: Ubuntu 24.04.1 LTS
          Kernel: Linux 6.8.0-1015-aws
    Architecture: x86-64
```

- **Important parts:** `Static hostname` is the persistent name saved in `/etc/hostname` (AWS EC2 defaults this to the private IP format like `ip-10-0-1-12`). `Chassis: vm` confirms it is running on a virtual machine.

Changing the hostname **requires `sudo`** because it modifies system configuration (`/etc/hostname` and kernel state):

```bash
sudo hostnamectl set-hostname web-app-01
```

Verify the change (no `sudo` needed):

```bash
hostnamectl --static
```

**Sample Output** (illustrative):
```text
web-app-01
```

#### Step 2: Check the lookup order in `/etc/nsswitch.conf`

Reading `/etc/nsswitch.conf` does **not** require `sudo`:

```bash
grep "^hosts:" /etc/nsswitch.conf
```

**Sample Output** (illustrative):
```text
hosts:          files dns
```

- **Important parts:** `files` comes before `dns`, meaning `/etc/hosts` is always checked first. On some Ubuntu desktops or VMs you may also see `mdns4_minimal [NOTFOUND=return]` between `files` and `dns` (used for `.local` multicast DNS), while `files` remains first.

#### Step 3: Add a local mapping in `/etc/hosts`

Editing `/etc/hosts` **requires `sudo`** (it is owned by `root`). View it without `sudo`, or append an entry using `sudo`:

```bash
cat /etc/hosts
```

**Sample Output** (illustrative):
```text
127.0.0.1 localhost
10.0.1.25 db.internal db

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
```

- **Important parts:**
  - `127.0.0.1 localhost`: Always keep this intact; local apps and services rely on `localhost` resolving to the loopback IP.
  - `10.0.1.25 db.internal db`: Maps `10.0.1.25` to both the full name (`db.internal`) and a short alias (`db`).

#### Step 4: Verify resolution order with `getent`

Use `getent hosts` (no `sudo` needed) because it follows `/etc/nsswitch.conf` just like real applications (unlike `dig` or `nslookup`, which query DNS directly and ignore `/etc/hosts`):

```bash
getent hosts db.internal
```

**Sample Output** (illustrative):
```text
10.0.1.25       db.internal db
```

- **Important parts:** This confirms Linux resolved `db.internal` to `10.0.1.25` using `/etc/hosts` without needing a DNS record.

---

### 6. Important points
- **Never delete `127.0.0.1 localhost`:** Breaking `localhost` in `/etc/hosts` can break databases, Nginx upstreams, SSH tunneling, and local health checks.
- **Update `/etc/hosts` when changing hostname:** Some tools (including `sudo` itself) try to resolve the local hostname; if your new hostname isn't mapped to `127.0.1.1` or `127.0.0.1` in `/etc/hosts`, `sudo` may print `unable to resolve host web-app-01`.
- **`dig` and `nslookup` ignore `/etc/hosts`:** They talk directly to DNS servers. Always test full system resolution (including `/etc/hosts`) with `getent hosts <name>` or `ping`.
- **Order in `/etc/nsswitch.conf` is strict:** If someone changes `hosts: files dns` to `hosts: dns files`, DNS is queried first and `/etc/hosts` only acts as a fallback.
- **Static vs. Transient vs. Pretty hostnames:** `hostnamectl` manages three types of hostnames.

| Hostname Type | Purpose | Stored In | Allowed Characters |
| :--- | :--- | :--- | :--- |
| **Static** | Traditional kernel/system hostname | `/etc/hostname` | Lowercase letters, digits, hyphens (`web-app-01`) |
| **Transient** | Dynamic name from network/DHCP | Kernel memory (runtime) | Same as static (falls back to static if unset) |
| **Pretty** | Human-friendly display name | `/etc/machine-info` | Free-form UTF-8 (`Production Web Server #1`) |

---

### 7. DevOps relevance
- **AWS EC2 & VPCs:** Newly launched EC2 instances get generic names like `ip-172-31-10-5`. DevOps teams set meaningful hostnames via EC2 User Data (`hostnamectl set-hostname ...`) so Prometheus metrics, CloudWatch logs, and SSH prompts clearly show the server role and environment.
- **Docker & Containers:** Docker automatically manages `/etc/hosts` inside every container (mapping the container's own ID/hostname to its bridge IP) and uses an internal embedded DNS server (`127.0.0.11`) for container-to-container names.
- **Kubernetes:** Every Pod gets its own hostname (the Pod name) and an auto-generated `/etc/hosts` file. You can also inject extra host entries into a Pod's `/etc/hosts` using `spec.hostAliases` when integrating with legacy servers that lack DNS records.
- **Nginx & Local Testing:** Before cutting over public DNS for a new site, engineers edit `/etc/hosts` on their laptop (Windows: `C:\Windows\System32\drivers\etc\hosts`, Linux/macOS: `/etc/hosts`) to point `app.company.com` to the new server IP and verify Nginx virtual hosts and SSL certificates safely.
- **CI/CD Pipelines (GitHub Actions / Ansible):** Configuration management tools like Ansible use inventory hostnames and often populate `/etc/hosts` across private clusters where no internal DNS server exists.

---

### 8. Quick revision
- **`hostnamectl`** views (no `sudo`) and persistently sets (`sudo hostnamectl set-hostname <name>`) a Linux server's hostname in `/etc/hostname` without rebooting.
- **`/etc/hosts`** provides local IP-to-hostname mappings (`<IP> <hostname> [alias...]`), and `127.0.0.1 localhost` must always remain present.
- **`/etc/nsswitch.conf`** controls lookup order via the `hosts:` line—`hosts: files dns` ensures `/etc/hosts` is checked before DNS.
- Use **`getent hosts <name>`** (not `dig` or `nslookup`) to test whether `/etc/hosts` resolution is working as applications see it.
