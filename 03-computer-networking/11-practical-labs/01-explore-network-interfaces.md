# Lab 1: Explore Network Interfaces on Ubuntu EC2

### 1. Objective
Learn how to inspect network interfaces, IPv4/IPv6 addresses, MAC addresses, MTU values, and operational link states on an Ubuntu AWS EC2 instance using the modern `ip addr` and `ip link` commands. By the end of this lab, you will be able to read Linux network interface output confidently without making risky configuration changes.

---

### 2. Prerequisites
- An active **Ubuntu Server** AWS EC2 instance (e.g., Ubuntu 22.04 LTS or 24.04 LTS on a `t2.micro` or `t3.micro` Free Tier instance).
- An EC2 **Security Group** allowing inbound **SSH (TCP port 22)** from your Windows laptop's public IP address.
- Your AWS `.pem` private key file saved on your Windows laptop.
- **Windows PowerShell** connected to the EC2 instance via SSH:
  ```powershell
  ssh -i "C:\path\to\your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- **Packages/Tools:** The `iproute2` package (provides the `ip` command) is pre-installed by default on Ubuntu EC2 instances—no extra installations or additional AWS resources are required.

---

### 3. Commands / Configuration
All inspection commands in this lab are **read-only** and safe to execute as the normal `ubuntu` user (no `sudo` required).

> **Safety Warning (Avoiding SSH Lockout):**  
> Never run interface-modifying commands like `sudo ip link set ens5 down` or `sudo ip addr flush dev ens5` on your active primary interface while connected over SSH (TCP port 22). Doing so will immediately drop your network connection and lock you out of the instance until you reboot it from the AWS Console.

#### Step 1: Verify your current user and prompt
Confirm you are connected to your EC2 instance as the standard `ubuntu` user.
- **Privilege level:** Normal user (`ubuntu`, no `sudo` needed)
```bash
whoami
hostname
```
- **What it does:** Displays your active Linux username (`ubuntu`) and the private hostname of your EC2 instance.

#### Step 2: List all network interfaces and their link states (`ip link`)
Inspect Layer 2 (Data Link) details such as interface names, operational state, MTU, and MAC addresses.
- **Privilege level:** Normal user (`ubuntu`, no `sudo` needed)
```bash
ip link show
```
- **What it does:** Lists every network interface on the instance (`lo`, `ens5` or `eth0`), showing hardware MAC addresses, Maximum Transmission Unit (MTU), and whether the link is `UP` or `DOWN`. *(Tip: `ip l` is a valid shorthand.)*

#### Step 3: Inspect IP addresses assigned to interfaces (`ip addr`)
View both Layer 2 link details and Layer 3 (Network) IP addresses together.
- **Privilege level:** Normal user (`ubuntu`, no `sudo` needed)
```bash
ip addr show
```
- **What it does:** Displays all interfaces along with their assigned IPv4 (`inet`) and IPv6 (`inet6`) addresses, subnet masks in CIDR notation (e.g., `/20`), and broadcast addresses. *(Tip: `ip a` is a valid shorthand.)*

#### Step 4: Filter output for your primary EC2 network interface
On modern AWS EC2 Nitro instances (such as `t3.micro`), the primary Elastic Network Interface (ENI) is typically named `ens5` (older instances may use `eth0`). Focus on just that interface to reduce clutter.
- **Privilege level:** Normal user (`ubuntu`, no `sudo` needed)
```bash
ip -c addr show dev ens5
```
*(If your instance uses `eth0` instead of `ens5`, replace `ens5` with `eth0`.)*
- **What it does:** Filters `ip addr` output to show only `ens5`, while `-c` adds color highlighting so interface names, states, and IP addresses are easier to scan.

#### Step 5: View compact interface summary (`-brief`)
Get a clean, single-line-per-interface table—ideal for quick checks.
- **Privilege level:** Normal user (`ubuntu`, no `sudo` needed)
```bash
ip -br addr show
ip -br link show
```
- **What it does:**
  - `ip -br addr show` displays interface name, status (`UP`/`UNKNOWN`), and assigned IP addresses in one compact line per interface.
  - `ip -br link show` displays interface name, status, and MAC address in one compact line per interface.

#### Step 6: Cleanup
This lab uses only read-only inspection commands; **no files, firewall rules, services, or extra AWS resources were created**.
1. When finished, cleanly close your SSH session back to Windows PowerShell:
   ```bash
   exit
   ```
2. **Cost-saving reminder:** If you are done practicing for the day, open the **AWS EC2 Console**, select your instance, and choose **Instance state → Stop instance** (or **Terminate instance** if you no longer need it) to avoid unexpected AWS charges.

---

### 4. Expected Output
Below is **illustrative sample output** from an Ubuntu EC2 `t3.micro` instance in a default AWS VPC. Your exact interface name (`ens5` vs `eth0`), private IP address, and MAC address will differ.

#### Illustrative Sample Output: `ip link show`
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    altname enp0s5
```

#### Illustrative Sample Output: `ip addr show`
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff
    altname enp0s5
    inet 172.31.18.42/20 metric 100 brd 172.31.31.255 scope global dynamic ens5
       valid_lft 2841sec preferred_lft 2841sec
    inet6 fe80::81b:2cff:fe3d:4e5f/64 scope link
       valid_lft forever preferred_lft forever
```

#### Illustrative Sample Output: `ip -br addr show`
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens5             UP             172.31.18.42/20 fe80::81b:2cff:fe3d:4e5f/64
```

---

### 5. Explanation
Understanding the key fields in the output helps you diagnose connectivity issues quickly:

- **`1: lo` (Loopback Interface):**  
  A virtual software-only interface (`127.0.0.1/8` for IPv4, `::1/128` for IPv6) used by the operating system to talk to services running locally on the same EC2 instance. Its state commonly shows `UNKNOWN` because it has no physical cable or link partner; this is normal.
- **`2: ens5` (Primary Elastic Network Interface):**  
  Your EC2 instance's virtual network card (ENI) attached to the AWS VPC subnet. (`altname enp0s5` is an alternative predictable hardware name.)
- **`<BROADCAST,MULTICAST,UP,LOWER_UP>` (Interface Flags):**
  - `UP`: The interface is administratively enabled in the OS.
  - `LOWER_UP`: The underlying virtual link/carrier is active (similar to having a network cable plugged in).
  - `BROADCAST` / `MULTICAST`: The interface supports broadcast and multicast Ethernet frames.
- **`mtu 9001` (Maximum Transmission Unit):**  
  The largest packet size (in bytes) the interface can send without fragmentation. AWS EC2 instances support **9001-byte Jumbo Frames** inside a VPC (`lo` uses `65536`; standard Ethernet elsewhere is often `1500`).
- **`state UP`:**  
  Confirms the interface is operationally active and able to pass traffic. If this reads `DOWN`, the interface cannot send or receive packets.
- **`link/ether 0a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff`:**  
  The Layer 2 **MAC address** of your virtual network card, followed by the Ethernet broadcast MAC (`ff:ff:ff:ff:ff:ff`).
- **`inet 172.31.18.42/20 ... brd 172.31.31.255 scope global dynamic ens5`:**  
  - `172.31.18.42/20`: The **private VPC IPv4 address** and subnet mask (`/20` = `255.255.240.0`). Notice you see your *private* IP here, not the EC2 *public* IP—AWS performs 1:1 NAT at the Internet Gateway outside the OS.
  - `dynamic`: The IP was assigned automatically via DHCP by AWS.
  - `valid_lft 2841sec`: Remaining DHCP lease time in seconds (Ubuntu automatically renews it before expiry).
- **`inet6 fe80::.../64 scope link`:**  
  An auto-generated IPv6 link-local address valid only within the local subnet (`scope link`).

---

### 6. Troubleshooting Tips

1. **`Device "ens5" does not exist` when running `ip addr show dev ens5`**
   - **Cause:** Older EC2 instance types (like `t2.micro`) or different virtualization drivers name the primary interface `eth0` or `enX0` instead of `ens5`.
   - **Fix:** Run `ip -br link show` first to see the exact interface name on your instance, then substitute that name into your command (e.g., `ip -c addr show dev eth0`).

2. **`WARNING: UNPROTECTED PRIVATE KEY FILE!` when connecting from Windows PowerShell**
   - **Cause:** Windows file permissions on your `.pem` key are too open, so OpenSSH refuses to use it.
   - **Fix:** In Windows PowerShell (no Linux changes needed), restrict permissions on your `.pem` file so only your Windows user can read it:
     ```powershell
     icacls "C:\path\to\your-key.pem" /inheritance:r
     icacls "C:\path\to\your-key.pem" /grant:r "$($env:USERNAME):(R)"
     ```

3. **Cannot find the EC2 Public IP inside `ip addr` output**
   - **Cause:** Inside an AWS VPC, the Ubuntu OS only sees its **private** IPv4 address (e.g., `172.31.x.x` or `10.0.x.x`). AWS maps the public IP externally at the Internet Gateway.
   - **Fix:** Check the **AWS EC2 Console → Instances → Public IPv4 address** when you need the public IP for SSH, and use the `ip addr` output when checking internal VPC networking.

4. **`ifconfig: command not found` if you try legacy tutorials**
   - **Cause:** Older networking tools (`net-tools` / `ifconfig`) are deprecated and not installed by default on modern Ubuntu releases.
   - **Fix:** Use `ip addr` and `ip link` from the built-in `iproute2` suite instead—they show more accurate information (like `LOWER_UP`, `altname`, and lease lifetimes) without needing extra packages.

---

### 7. What I Learned
- How to inspect Layer 2 link states, MAC addresses, and MTU sizes on Ubuntu using `ip link show`.
- How to inspect Layer 3 IPv4/IPv6 addresses, CIDR prefixes, and DHCP lease lifetimes using `ip addr show` and compact `-br` views.
- How to identify the loopback interface (`lo`) versus the primary AWS Elastic Network Interface (`ens5` or `eth0`).
- Why an AWS EC2 instance displays its **private VPC IP** in `ip addr` rather than its public IPv4 address.
- How to safely perform read-only network diagnostics without risking an SSH lockout on port 22.
