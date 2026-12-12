# VPN (Virtual Private Network)

### 1. What is it?
A **VPN (Virtual Private Network)** creates a secure, **encrypted tunnel** (a protected virtual pathway) across an untrusted public network like the internet. It uses **encapsulation** (wrapping your original network packet inside another packet) and encryption so your device behaves as if it is directly plugged into a private network.

---

### 2. Why is it needed?
- **Protects data on public networks:** Prevents attackers on public Wi-Fi or ISP networks from reading or tampering with unencrypted traffic.
- **Avoids exposing private servers to the internet:** Lets you reach internal databases, admin panels, and private AWS EC2 instances without giving them public IP addresses or opening SSH (`22`) to `0.0.0.0/0`.
- **Connects remote workers securely:** Gives remote engineers secure access to company internal resources from anywhere.
- **Links separate networks:** Connects an on-premises office network to a cloud network (such as an AWS VPC) over the internet as one unified private network.

---

### 3. How does it work?
1. **Authentication & Key Exchange:** The VPN client (your laptop) and VPN server verify each other's identity (using public/private keys or certificates) and agree on encryption keys.
2. **Encryption:** When you send traffic to a private IP (e.g., `10.0.2.50`), the VPN virtual network interface (such as `wg0` or `tun0`) encrypts the entire original IP packet.
3. **Encapsulation:** The encrypted payload is wrapped inside a new outer packet (usually **UDP**) addressed to the VPN server's public IP.
4. **Transit over Public Internet:** The outer packet travels across normal internet routers; anyone intercepting it sees only encrypted gibberish between two public IPs.
5. **Decapsulation & Decryption:** The VPN server strips the outer packet, decrypts the inner packet, and forwards it to the target inside the private network.
6. **Return Path:** The private server replies to the VPN gateway, which encrypts and sends the response back through the tunnel to your device.

---

### 4. Real-world example
Imagine two bank branches separated by a busy public highway. Instead of carrying cash bags openly in regular cars, the bank sends an **armored, locked truck** along the public road. Everyone on the highway can see the truck moving from Branch A to Branch B, but nobody can see inside or tamper with what it carries. Once it arrives inside Branch B's garage, the cargo is unloaded safely.

---

### 5. Technical example
**Scenario:** You are on your Windows laptop at home and want to SSH into a **private Ubuntu EC2 instance** (`10.0.2.50`, no public IP) inside an AWS VPC (`10.0.0.0/16`). You connect via a **WireGuard** VPN server running on a small public EC2 bastion/gateway (`203.0.113.25`).

```text
+--------------------+         Encrypted UDP Tunnel          +----------------------------------+
|  Windows Laptop    |         (Internet, Port 51820)        |  AWS VPC (10.0.0.0/16)           |
|                    | ====================================> |                                  |
|  wg0: 10.8.0.2/24  |   Outer: Your IP -> 203.0.113.25      |  Public Subnet (10.0.1.0/24)     |
+--------------------+   Inner: 10.8.0.2 -> 10.0.2.50        |  +----------------------------+  |
                                                             |  | Ubuntu VPN Server          |  |
                                                             |  | Public IP: 203.0.113.25    |  |
                                                             |  | Private IP: 10.0.1.10      |  |
                                                             |  | wg0: 10.8.0.1/24           |  |
                                                             |  +-------------+--------------+  |
                                                             |                | Forwarded via   |
                                                             |                | VPC Routing     |
                                                             |                v                 |
                                                             |  Private Subnet (10.0.2.0/24)    |
                                                             |  +----------------------------+  |
                                                             |  | Private EC2 (App/DB)       |  |
                                                             |  | Private IP: 10.0.2.50      |  |
                                                             |  | Public IP: None            |  |
                                                             |  +----------------------------+  |
                                                             +----------------------------------+
```

**1. Check the WireGuard virtual interface on the Ubuntu VPN server (`sudo` not required):**
```bash
ip addr show wg0
```

**Sample Output (illustrative):**
```text
4: wg0: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1420 qdisc noqueue state UNKNOWN group default qlen 1000
    link/none
    inet 10.8.0.1/24 scope global wg0
       valid_lft forever preferred_lft forever
```
- `wg0` is the virtual Layer 3 tunnel interface.
- `mtu 1420` is lower than standard `1500` to leave room for WireGuard encryption/UDP headers without packet fragmentation.
- `10.8.0.1/24` is the VPN server's internal tunnel IP.

**2. Inspect active WireGuard tunnel status (`sudo` required):**
```bash
sudo wg show
```

**Sample Output (illustrative):**
```text
interface: wg0
  public key: xTIBA5rboUvnH4htodjb6e697QjLERt1NAB4mZqp8Dg=
  private key: (hidden)
  listening port: 51820

peer: yAnz5TF+lXXJte14tji3zlMNq+hd2rYUIgJBgB3fBmk=
  endpoint: 198.51.100.42:54312
  allowed ips: 10.8.0.2/32
  latest handshake: 14 seconds ago
  transfer: 1.42 MiB received, 3.85 MiB sent
```
- `listening port: 51820`: UDP port opened in the AWS Security Group for VPN traffic.
- `endpoint`: The laptop's current public IP and source port.
- `allowed ips: 10.8.0.2/32`: Only packets from/to `10.8.0.2` are accepted for this peer (acts as both routing table and firewall).
- `latest handshake: 14 seconds ago`: Confirms the encrypted tunnel is alive and keys recently negotiated.

**3. SSH from your Windows laptop (or PowerShell) directly to the private EC2 IP (`sudo` not required):**
```bash
ssh ubuntu@10.0.2.50
```

**Sample Output (illustrative):**
```text
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-1015-aws x86_64)
ubuntu@ip-10-0-2-50:~$
```
*(Note: For this to work, the Ubuntu VPN server must have `net.ipv4.ip_forward=1` enabled, and the private EC2's Security Group must allow port `22` from the VPN server's private IP `10.0.1.10/32` or VPC CIDR.)*

---

### 6. Important points

#### Site-to-Site VPN vs Client VPN

| Feature | Site-to-Site VPN | Client (Remote Access) VPN |
| :--- | :--- | :--- |
| **What it connects** | Two entire networks (e.g., Office Router ↔ AWS VPC) | One user device ↔ Private network (e.g., Laptop ↔ AWS VPC) |
| **Tunnel endpoints** | Dedicated gateways/routers on both sides | Software agent on user device ↔ VPN server/gateway |
| **Common protocols** | **IPsec** (IKEv2), WireGuard | **WireGuard**, **OpenVPN**, IPsec |
| **Best use case** | Always-on link between on-prem data center and cloud | Developers/admins accessing private cloud resources remotely |

#### WireGuard vs OpenVPN

| Feature | WireGuard | OpenVPN |
| :--- | :--- | :--- |
| **Runs in** | Linux kernel space (very fast) | User space (slightly more overhead) |
| **Transport protocol** | **UDP only** | **UDP** (preferred) or **TCP** (port `443` fallback) |
| **Authentication** | Static Curve25519 public/private keys | TLS certificates + optional username/password/MFA |
| **Codebase & Speed** | ~4,000 lines of code; minimal latency, fast roaming | Mature, larger codebase; heavier CPU usage |
| **Firewall bypass** | Can be blocked on strict networks blocking unknown UDP | Can run on TCP `443` to look like HTTPS traffic |

- **Split Tunneling vs Full Tunneling:**
  - *Split tunnel:* Only traffic bound for private CIDRs (e.g., `10.0.0.0/16`) enters the VPN; normal web browsing goes straight to the internet (faster, less load on VPN server).
  - *Full tunnel:* `0.0.0.0/0` goes through the VPN (all traffic exits via the VPN gateway; good for untrusted Wi-Fi or strict auditing).
- **Avoid TCP-over-TCP:** Running a TCP-based VPN (like OpenVPN in TCP mode) for TCP inner traffic (like SSH or HTTPS) can cause "TCP meltdown" (double retransmissions) on lossy connections—prefer **UDP**.

---

### 7. DevOps relevance
- **AWS Networking:**
  - **AWS Site-to-Site VPN** connects corporate offices to an AWS Virtual Private Gateway or Transit Gateway using redundant IPsec tunnels.
  - **AWS Client VPN** (managed OpenVPN endpoint) or self-hosted **WireGuard/Pritunl** lets engineers access private EC2s, internal Application Load Balancers, and RDS databases without public exposure.
- **Linux Administration:** Building a Linux VPN gateway requires enabling IP forwarding (`/etc/sysctl.conf` → `net.ipv4.ip_forward=1`), configuring `wg-quick` or `openvpn` as a `systemd` service, and setting `iptables`/`nftables` `MASQUERADE` rules if the private subnet lacks a route back to the VPN pool.
- **Kubernetes & Docker:** Private EKS/K8s control planes and internal container registries are placed in private subnets; DevOps engineers use a VPN to run `kubectl` against private cluster APIs. Mesh VPN tools like **Tailscale** (built on WireGuard) are also run as Docker containers or Kubernetes sidecars to link multi-cloud services.
- **CI/CD:** Self-hosted GitHub Actions runners inside a private VPC (or connected over WireGuard) can deploy directly to private EC2 instances or internal Kubernetes clusters without exposing deployment ports to the internet.

---

### 8. Quick revision
- A **VPN** builds an encrypted tunnel over a public network so remote devices or networks can communicate as if they are on the same private LAN.
- **Client VPN** connects individual laptops to a private network; **Site-to-Site VPN** links two entire networks (such as an office LAN and an AWS VPC).
- **WireGuard** is modern, lightweight, kernel-level, and UDP-only; **OpenVPN** is mature, certificate-based, and supports TCP port `443` when restrictive firewalls block UDP.
- To reach a **private EC2** over a Linux VPN gateway, you need an active tunnel (`wg0`/`tun0`), `net.ipv4.ip_forward=1` on the gateway, and proper VPC/Security Group rules.
- Prefer **split tunneling** for developer access to AWS VPCs so normal internet traffic does not saturate your VPN gateway.
