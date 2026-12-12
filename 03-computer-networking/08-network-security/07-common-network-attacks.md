# Common Network Attacks & Defenses

### 1. What is it?
Common network attacks are deliberate techniques attackers use to disrupt availability, intercept traffic, steal credentials, or map vulnerable services across a network. Network defenses are the layered controls—such as firewalls, encryption, rate limiting, and automated monitoring—that detect, block, or absorb these threats before they compromise your servers or cloud infrastructure.

---

### 2. Why is it needed?
Understanding common attacks and their defenses is essential because:
- **Prevent downtime:** Distributed Denial of Service (DDoS) attacks can overwhelm web servers like Nginx and make applications unreachable for real users.
- **Protect sensitive data in transit:** Man-in-the-Middle (MITM) and DNS spoofing attacks trick clients into talking to an attacker or sending unencrypted traffic.
- **Stop unauthorized server access:** Automated bots constantly scan public IPs (Port Scanning) and guess passwords (Brute-force SSH) on cloud instances such as AWS EC2.
- **Reduce attack surface early:** Integrating security checks into infrastructure and CI/CD pipelines (DevSecOps) catches misconfigurations before attackers exploit them.

---

### 3. How does it work?
Most network intrusions follow a predictable sequence, and defenses target each stage:

1. **Reconnaissance (Port Scanning):** The attacker sends probes (like TCP SYN packets) to a server's IP range to discover open ports (e.g., `22`, `80`, `443`) and running software versions.
2. **Initial Access / Exploitation (Brute-force SSH & DNS Spoofing):**
   - For **Brute-force SSH**, bots try thousands of username/password combinations against port `22`.
   - For **DNS Spoofing**, forged DNS responses map a trusted domain (like `api.example.com`) to a malicious IP address.
3. **Interception (Man-in-the-Middle / MITM):** The attacker positions themselves between the client and server (e.g., via ARP poisoning on local Wi-Fi or rogue routing) to read or alter traffic.
4. **Disruption (DDoS):** A botnet (thousands of compromised devices) floods the target's bandwidth, CPU, or connection table with massive traffic so legitimate users cannot connect.
5. **Defense-in-Depth Mitigation:** Firewalls (AWS Security Groups, `ufw`) drop unwanted ports, TLS/SSH encryption defeats MITM eavesdropping, `fail2ban` and key-only SSH stop brute-force attacks, DNSSEC validates DNS records, and CDNs/WAFs (like CloudFront + AWS Shield) absorb DDoS floods.

---

### 4. Real-world example
Imagine a popular coffee shop:
- **Port Scanning** is someone walking around the building checking which doors and windows are unlocked.
- **Brute-force SSH** is trying a ring of 10,000 keys on the back staff door until one fits.
- **MITM** is a fake barista standing between you and the real cashier, repeating your order while secretly writing down your credit card details.
- **DNS Spoofing** is swapping the street sign outside so customers walk into a look-alike fake shop instead.
- **DDoS** is hiring a crowd of 5,000 people to stand in line asking nonsense questions so real customers can never reach the counter.

The shop defends itself by locking unused doors (firewall), requiring ID badges instead of guessable PINs (SSH keys), using sealed envelopes (TLS), and hiring security bouncers at the entrance (WAF/rate limiting).

---

### 5. Technical example
Consider a Windows laptop connecting via SSH to an Ubuntu EC2 instance inside an AWS VPC running Nginx, while attackers on the internet probe the server.

```text
[Internet Bots] --(Port Scan / SSH Brute Force / DDoS)--> [AWS Shield / Security Group]
                                                                    |
                                                          (Allows only 22, 80, 443)
                                                                    v
[Windows Laptop] ===(Encrypted SSH w/ Key / TLS 1.3)===> [Ubuntu EC2: fail2ban + ufw + Nginx]
```

#### Inspecting brute-force SSH attempts and active bans on Ubuntu EC2
Check recent failed SSH logins (requires `sudo` because `/var/log/auth.log` is owned by `root`/`adm` on Ubuntu):

```bash
sudo grep "Failed password" /var/log/auth.log | tail -n 5
```

**Sample Output (illustrative):**
```text
2026-12-13T03:41:10.112Z ip-10-0-1-24 sshd[4821]: Failed password for invalid user admin from 203.0.113.45 port 51922 ssh2
2026-12-13T03:41:12.408Z ip-10-0-1-24 sshd[4825]: Failed password for root from 203.0.113.45 port 51940 ssh2
2026-12-13T03:41:14.901Z ip-10-0-1-24 sshd[4829]: Failed password for ubuntu from 198.51.100.77 port 44102 ssh2
```

- `invalid user admin` / `root`: Bots guessing common default usernames.
- `203.0.113.45`: Source IP of the attacker (an example documentation IP).

Now check `fail2ban` status (requires `sudo` to communicate with the root-owned `fail2ban` socket):

```bash
sudo fail2ban-client status sshd
```

**Sample Output (illustrative):**
```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 2
|  |- Total failed:     48
|  `- File list:        /var/log/auth.log
`- Actions
   |- Currently banned: 1
   |- Total banned:     6
   `- Banned IP list:   203.0.113.45
```

- `Currently banned: 1`: `fail2ban` automatically added a firewall rule blocking `203.0.113.45` after repeated failures.

#### Checking listening ports locally (no `sudo` needed for basic socket list)
```bash
ss -tuln
```

**Sample Output (illustrative):**
```text
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port
tcp    LISTEN  0       511            0.0.0.0:80           0.0.0.0:*
tcp    LISTEN  0       511            0.0.0.0:443          0.0.0.0:*
tcp    LISTEN  0       128            0.0.0.0:22           0.0.0.0:*
```

- `0.0.0.0:22`, `80`, `443`: Only SSH, HTTP, and HTTPS are open; no unexpected database ports (like `3306` or `5432`) are exposed publicly.

---

### 6. Important points

| Attack | Goal / Impact | Primary Target | Key Mitigations |
| :--- | :--- | :--- | :--- |
| **DDoS** | Exhaust bandwidth, CPU, or connection limits (availability loss) | Public web apps, APIs, DNS | CDN + WAF (CloudFront, Cloudflare), AWS Shield, Nginx `limit_req`, auto-scaling |
| **MITM** | Eavesdrop on or tamper with data in transit | Unencrypted HTTP, public Wi-Fi, weak TLS | HTTPS everywhere (TLS 1.2/1.3), HSTS, SSH host-key verification |
| **Port Scanning** | Map open ports and fingerprint services | Public IPs & subnets | Least-privilege firewalls (AWS Security Groups, `ufw`), close unused services |
| **Brute-force SSH** | Gain shell access via guessed credentials | Port `22` (`sshd`) | Disable password auth (`PasswordAuthentication no`), SSH keys, `fail2ban`, AWS SSM Session Manager |
| **DNS Spoofing** | Redirect users to malicious servers | DNS resolvers & caches | DNSSEC, DNS over HTTPS/TLS (DoH/DoT), verified TLS certificates |

- **Never ignore SSH host-key warnings:** If your Windows SSH client prints `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`, investigate before connecting—it can indicate a MITM attack (or a rebuilt EC2 instance).
- **Rate limiting vs. DDoS:** Nginx `limit_req` protects against small floods or abusive API clients, while large volumetric DDoS attacks must be absorbed upstream at the edge (CDN/cloud provider) before reaching your EC2 network interface.

---

### 7. DevOps relevance
- **Linux Administration:** Harden `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `PermitRootLogin no`), enable `ufw` (allowing only required ports), install `fail2ban`, and keep `unattended-upgrades` enabled.
- **AWS & Cloud Networking:** Restrict SSH (`22`) in AWS Security Groups to your specific office/VPN CIDR (or remove port `22` entirely and use **AWS Systems Manager Session Manager**). Front public apps with **AWS CloudFront + WAF + AWS Shield** and use **Route 53 with DNSSEC**.
- **Docker & Kubernetes:** Never bind internal database containers (`-p 0.0.0.0:5432:5432`) to all interfaces—use `127.0.0.1` or internal Docker bridge networks. In Kubernetes, apply **NetworkPolicies** to block lateral port scanning between pods, and enforce mTLS (e.g., via Istio/Linkerd) to prevent internal MITM.
- **CI/CD & DevSecOps Mitigations:**
  - Run automated security scans in **GitHub Actions** (e.g., `tfsec`/`Checkov` to catch `0.0.0.0/0` on port `22` in Terraform, `Trivy` for container vulnerabilities, and `Gitleaks` to block committed SSH keys).
  - Use **OIDC federation** in GitHub Actions instead of long-lived static AWS keys so leaked tokens cannot be abused.

---

### 8. Quick revision
- **Port scanning** maps open doors; defend with least-privilege AWS Security Groups and `ufw` so only necessary ports are exposed.
- **Brute-force SSH** guesses passwords on port `22`; eliminate it with SSH key-only authentication, `fail2ban`, and AWS SSM Session Manager.
- **MITM & DNS spoofing** intercept or redirect traffic; prevent them with strict TLS 1.3 (HTTPS), SSH host-key verification, and DNSSEC.
- **DDoS** overwhelms capacity; mitigate at the edge with CDNs, WAFs, AWS Shield, and Nginx rate limiting.
- **DevSecOps** shifts defenses left by scanning Terraform/Kubernetes configs in CI/CD (blocking `0.0.0.0/0` rules and leaked keys) before deployment.
